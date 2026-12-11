# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Nguyễn Ngọc Vinh · MSSV: 2A202603877 · Máy đo: 11th Gen Intel Core i5-1135G7 @ 2.40GHz (4 cores, 8 logical processors), Windows 11 Home Single Language 10.0.26300, Python 3.12.10

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI availability là tỷ lệ request trả HTTP 200 trên tổng request. SLI độ trễ là p95 TTFT của các request thành công. Mục tiêu là availability ≥ 99% trong 30 ngày và p95 TTFT ≤ 800 ms (`results/baseline.json`). TTFT đo thời gian từ lúc gửi request đến token đầu tiên, phản ánh thời gian chờ trước khi người dùng thấy phản hồi. TPOT đo thời gian trung bình giữa các token sau token đầu, phản ánh tốc độ stream. Một phản hồi có thể bắt đầu chậm do xếp hàng rồi stream nhanh, nên cần theo dõi hai chỉ số riêng.

**A2.** Lượt `py lab.py all` gần nhất ghi p95 TTFT **188 ms** trên 137 request; cả 137 response đều là 200 (`success_rate=1.0`) trong `results/baseline.json`. Tính lại từ `results/baseline.requests.jsonl`: lọc status 200 có `ttft_ms`, sắp xếp 137 giá trị theo thứ tự tăng dần và lấy hạng ⌈0,95 × 137⌉ = 131. Giá trị ở hạng này là **188 ms**.

**A3.** Với SLO availability 99%, error budget 30 ngày là **432 phút**. Ở 300 request/phút trong 30 ngày (12,960,000 request), 1% tương ứng **129,600 request lỗi**.

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau khi bật các hook resilience:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | 0.7681 / 172 ms / 1.000 | 0.0000 / N/A / 1.000 | 0.8519 / 172 ms / 1.000 |
| policy hiện tại (`results/chaos.json`) | 1.0000 / 250 ms / 1.290 | 1.0000 / 156 ms / 1.174 | 0.8889 / 1125 ms / 1.210 |

Các ngưỡng success và amplification của `errors`/`outage` đạt rubric ở lượt này. Trong log `results/chaos-ratelimit.requests.jsonl`, có request `provider_429` với 4 attempts và `total_ms=2063`, cùng các request bị breaker mở từ chối.

Bảng đo tác động gộp của các hook. Retry cho lỗi tạm thời thêm cơ hội thành công và tăng số lần gọi upstream. Circuit breaker chặn các lượt gọi tiếp theo khi upstream liên tục lỗi. Fallback chuyển request sang model dự phòng khi đường chính không phục vụ được. Hai lượt đo này chưa tách riêng đóng góp của từng hook.

**B2.** Policy hiện retry status 429, 503 và 504. Với 429, quota có thể hồi lại sau thời gian `retry-after`. Với 503 và 504, upstream có thể phục hồi sau quá tải hoặc timeout tạm thời. Các lỗi như 400, 401 và 403 cần sửa request, thông tin xác thực hoặc quyền. Gửi lại nguyên request sẽ tiếp tục tiêu tốn tài nguyên và thường cho cùng kết quả.

**B3.** Starter ratelimit có success `0.8519` và p95 TTFT `172 ms`. Policy hiện tại đạt success `0.8889`, p95 TTFT `1125 ms` và amplification `1.210` (`results/before/chaos.json`, `results/chaos.json`). Chờ `retry-after` tạo cơ hội để quota hồi lại, đồng thời kéo dài thời gian đến token đầu. Với SLO 800 ms, nên chỉ retry khi thời gian chờ cộng với TTFT dự kiến còn vừa deadline. Khi không đủ thời gian, trả lỗi sớm giúp giảm chờ và tránh tạo thêm tải upstream. Số đo hiện tại cho thấy policy vẫn vượt SLO TTFT khi gặp rate limit.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Policy đang dùng `tenant_rate_per_s=13` request/s và `tenant_burst=12` (`submission/policy.py`). Tốc độ refill giới hạn tải duy trì của từng tenant. Burst cho phép một tenant gửi một cụm request khi bucket đầy. Mỗi tenant có bucket riêng, nên tổng tốc độ được nhận vẫn có thể vượt capacity dùng chung khi các tenant cùng bận. Một burst đầy cũng có thể vượt số slot rảnh và tạo hàng đợi. Để chọn hai tham số từ số đo, lấy vùng còn đạt SLO trong `results/ramp.csv` làm mốc cho tổng tải duy trì, chia theo nhu cầu tenant và kiểm burst bằng p95 TTFT. Kết quả fairness ở C2 cho thấy cấu hình hiện tại chưa bảo vệ được SLO của `shop`.

**C2.** Khi chuyển từ starter sang policy hiện tại, `shop.good_rate` tăng từ 0,1111 lên 0,6944 và p95 TTFT giảm từ 10.000 xuống 1.109 ms. Với `noisy`, good rate tăng từ 0,0492 lên 0,3967 và p95 TTFT giảm từ 9.906 xuống 812 ms (`results/before/fairness.json`, `results/fairness.json`). Log `results/fairness.requests.jsonl` ghi các request trả 503 với `reason=shed` và `attempts=0`. Từ chối ngay ở gateway giúp các request này khỏi chờ slot và giữ capacity cho các request đã được nhận. `shop.good_rate` vẫn dưới ngưỡng rubric 0,90.

**C3.** Mỗi replica có bộ nhớ riêng, nên cùng một tenant có thể tiêu quota độc lập trên từng replica và quota hiệu dụng tăng khi scale. Có thể dùng một Redis key cho mỗi tenant và chạy Lua để đọc trạng thái, refill, kiểm tra rồi trừ quota trong cùng thao tác nguyên tử. Tính chi phí theo token đầu vào và dự trù token đầu ra khi cần, vì prompt và độ dài phản hồi khác nhau sẽ tiêu thụ tài nguyên khác nhau.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Cả starter và policy hiện tại đều có đầu gối ở bậc 16 req/s theo `first_step_below_slo_rps`. Đây là bậc đầu tiên mà `good_rate` xuống dưới 0,99. Ở bậc này, p95 TTFT giảm từ 875 ms xuống 781 ms và good rate tăng từ 0,8762 lên 0,9238. Goodput đỉnh tăng từ 15,33 lên 16,67 req/s. Tại bậc 28 req/s, goodput tăng từ 3,00 lên 14,67 req/s, bằng 88,0% đỉnh của policy hiện tại và đạt ngưỡng rubric 80%. p95 TTFT ở bậc này giảm từ 5.375 xuống 844 ms (`results/before/ramp.csv`, `results/before/ramp_meta.json`, `results/ramp.csv`, `results/ramp_meta.json`).

**D2.** Trung bình `total_ms` trong `results/baseline.requests.jsonl` là 412,3 ms. Dùng đây làm xấp xỉ thời gian giữ slot của `main-large` và lấy 6 decode slots từ `vlab/provider.py`, Little’s law `L = λ × W` cho ước lượng `6 / 0,4123 ≈ 14,6 req/s`. Ramp đạt goodput đỉnh 16,67 req/s (`results/ramp_meta.json`). Hai phép đo có phạm vi khác nhau: `total_ms` gồm thời gian đầu cuối, còn `W` trong phép tính theo slot phải là thời gian giữ slot. Goodput ramp cũng tính trên khoảng phát tải ngắn và có thể bao gồm request hoàn tất qua fallback. Vì vậy 14,6 req/s là ước lượng capacity của riêng model chính.

**D3.** Bậc tải cao nhất còn đạt SLO trong `results/ramp.csv` là 12 req/s offered load, với goodput đo được 11,83 req/s. Lấy mức goodput này làm mốc, cần 6 cụm gateway–provider độc lập để phục vụ 60 req/s đạt chuẩn theo ước lượng ⌈60 / 11,83⌉. Giả định load được chia đều, mỗi provider có slot và quota riêng, và tải có cùng phân bố độ dài prompt/response như lab. Nếu các gateway dùng chung provider, cần tăng capacity upstream tương ứng. Lab chưa đo giới hạn của riêng gateway.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Từ `results/alerts.json`, `page-fast` 14,4× trong 60 phút tương ứng 2% budget tại ngưỡng, `page-slow` 6× trong 360 phút tương ứng 5%, và `ticket-chronic` 1× trong 4320 phút tương ứng 10%. Các tỷ lệ tại ngưỡng dùng công thức `burn_rate × long_window_min / 43.200`, giả định lượng request đều theo thời gian. Trong replay, cả cửa sổ dài và ngắn phải đạt ngưỡng để kích hoạt luật. Fast burn tiêu thụ 4,66% budget và page sau 34 phút. Slow burn tiêu thụ 2,40% và page sau 273 phút. Chronic tiêu thụ 19,13% và ticket sau 2200 phút. Budget tiêu thụ thực tế dựa trên số request lỗi trong đợt so với budget của cả replay, có lưu lượng thay đổi theo giờ.

**E2.** Runbook cho `page-fast`

1. Xác nhận cả cửa sổ ngắn và dài vượt ngưỡng đã cấu hình. Mở dashboard availability, lượng request và burn rate theo hai cửa sổ. Khoanh vùng theo tenant và model bằng tỷ lệ 429/503/504, p95 TTFT, attempt/request, trạng thái breaker và tỷ lệ fallback. Đối chiếu request log và span bằng correlation ID.
2. Nếu lỗi tăng cùng một lần triển khai, rollback thay đổi đã xác định. Nếu upstream quá tải, giảm retry để hạ tải và shed sớm lưu lượng vượt quota. Nếu model chính suy giảm và model dự phòng còn capacity, chuyển phần tải phù hợp sang fallback. Sau mỗi bước, kiểm tra lại success, TTFT và attempt/request.
3. Escalate cho đội provider khi lỗi tập trung ở upstream hoặc fallback cũng bão hòa. Gọi người chỉ huy sự cố nếu ảnh hưởng lan sang nhiều tenant hoặc burn rate vẫn cao sau giảm thiểu. Đóng page khi cả hai cửa sổ xuống dưới ngưỡng, availability và p95 TTFT ổn định trở lại và nhóm đã ghi lại tác động cùng các việc cần theo dõi.

**E3.** Postmortem mô phỏng `fast_burn`

- **Tác động.** Đợt lỗi bắt đầu tại phút 7800 của replay, kéo dài 60 phút với tỷ lệ lỗi mô phỏng 25% và tiêu thụ 4,66% error budget 30 ngày (`results/alerts.json`).
- **Phát hiện.** `page-fast` phát cảnh báo sau 34 phút. Cửa sổ dài cần tích lũy đủ lỗi trước khi cả hai cửa sổ cùng vượt ngưỡng.
- **Nguyên nhân và phục hồi.** Replay chèn lỗi vào chuỗi dữ liệu để kiểm tra cảnh báo. Dữ liệu không ghi nhận nguyên nhân hạ tầng hoặc thao tác giảm thiểu. Đợt lỗi kết thúc theo lịch của replay.
- **Việc tiếp theo.** On-call SRE diễn tập runbook và ghi lại thời gian từ lúc nhận page đến lúc xác định tenant hoặc model bị ảnh hưởng. Đội gateway kiểm tra dashboard có đủ breakdown theo status, tenant và model, cùng chỉ số retry và fallback để chẩn đoán trong lần diễn tập tiếp theo.

## Ghi chú dùng AI

Đã dùng Copilot SDK trong VS Code để hỗ trợ đọc policy/kết quả lab và chỉnh sửa policy; tôi tự chạy các lệnh lab trong terminal và kiểm tra JSON/CSV được sinh ra. Codex hỗ trợ đối chiếu số liệu, tính lại p95 TTFT từ log và soạn các phần giải thích trong báo cáo.
