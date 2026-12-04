# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên dữ liệu tích hợp (`results/integration.json` và `results/quality.json`), số đơn vị lỗi và action từng chiều là: `Q01` 32/4054 (`HOLD`), `Q02` 8/2000 (`HOLD`), `Q03` 9/4252 (`QUARANTINE`), `Q04` 27/4252 (`QUARANTINE`), `Q05` 162/4090 (`WARN`), và `Q06` 60/4252 (`PASS`). Hai rule `Q05` (uniqueness) và `Q06` (timeliness) dùng mức `WARN` thay cho `HOLD` vì trùng lặp nguồn hoặc trễ nhận trong ngưỡng cảnh báo vẫn cho phép công bố kèm theo dõi, còn nếu đổi lên `HOLD` thì cả lô sẽ bị chặn công bố chỉ vì các bản ghi nhận lặp hoặc trễ nhẹ. Gold đối soát theo nhóm `(cutoff_utc, order_date_utc, region, currency)` bằng `compare_groups` vì tổng toàn lô có thể che giấu sai lệch bù trừ giữa các vùng hoặc ngày. Trong `results/gate.json` (`hold.order_diffs`), đơn `O-1042` ở Silver là `240.000` VND nhưng candidate ngây thơ cộng lặp thành `480.000` VND, làm nhóm `NORTH` lệch từ `2` hàng / `460.000` VND thành `3` hàng / `700.000` VND nên cổng trả `HOLD / GROUP_MISMATCH` và giữ con trỏ ở `gold-prev`.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Trong `results/quarantine.jsonl`, dòng `ingest_id = orders:0:816` (`raw_ref: order_events.jsonl#L817`, `rule_id = Q01`, `code = ACCURACY_MISMATCH`) ứng với đơn `O-00141`, `source_seq = 2`. Bản ghi này qua được Q04 (validity) vì `amount_vnd = 261500` là số nguyên không âm, `customer_id = "C-0141"` không trống và `status = "paid"` nằm trong miền hợp lệ, nhưng bị Q01 bắt vì `data/integration/payments_ledger.csv` (dòng 291) ghi số tiền đối chứng là `261000` VND (chênh 500 VND). Điều này cho thấy validity chỉ kiểm tra kiểu dữ liệu, cấu trúc và miền giá trị cục bộ chứ không thể phát hiện sai lệch nghiệp vụ so với thực tế giao dịch. Trong hệ thống thật, cần đối chiếu với nguồn sự thật độc lập (system of record) như sổ cái thanh toán (payment ledger), sao kê cổng thanh toán/ngân hàng hoặc bảng snapshot trạng thái đơn hàng từ hệ thống nguồn.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

Trong `results/ci/summary.json` và `results/ci/results.xml`, ba ca kiểm tra cho kết quả: `minor_rename` bị `BLOCK` với `BREAKING_REQUIRES_MAJOR` (vì đổi `status` sang `order_status` tạo `REMOVE` và `ADD` required đều là `BREAKING` nhưng chỉ tăng minor `1.4.0 -> 1.5.0`), `major_unapproved` bị `BLOCK` với `MISSING_CONSUMER_APPROVAL` (đã tăng `2.0.0` nhưng thiếu phê duyệt đủ từ consumer gắn đúng SHA-256 candidate), và `major_approved` đạt `PASS` với `MIGRATION_VERIFIED` (`fixture_check: PASS`). Khi đổi `status` sang `order_status`, cần tăng major lên `2.0.0`, giữ song song cả hai cột theo migration alias tối thiểu một chu kỳ phát hành (ví dụ 14–30 ngày để các consumer kịp chuyển đổi) và yêu cầu phê duyệt từ toàn bộ consumer bắt buộc (`revenue_dashboard`, `cancel_training_set`, `orders_agent`) cùng `orders_owner`. Theo `contracts/ownership.yaml`, dòng RACI là: **A**: `orders_owner`; **R**: `orders_steward`, `platform_custodian`; **C**: `privacy_officer`, `revenue_dashboard`, `cancel_training_set`, `orders_agent`.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong `results/lineage/deck/events.jsonl`, job `normalize_orders` mang `runId = 7924f02e-8cad-5692-bb04-7b3993fccb16` (có input `bronze.order_events` gắn facet `delta:14`). Đường lineage cấp cột đầy đủ tới view phục vụ agent là: `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`. Với coverage `2/3` trong `results/lineage/deck/impact.json`, cạnh từ `source.orders/status` sang `bronze.order_events/after.status` chưa được quan sát trong `events.jsonl` nên tác động từ nguồn tới `serving.orders_agent/order_status` chỉ có thể kết luận ở mức `POSSIBLE_IMPACT` (trong khi từ `bronze.order_events/after.status` trở đi là `CONFIRMED_IMPACT`). Để xác nhận thành `CONFIRMED_IMPACT` (`3/3` như trong `results/lineage/full/impact.json`), cần bổ sung cặp sự kiện `START` và `COMPLETE` hợp lệ của job ingest nguồn (tạo cạnh `source.orders/status` → `bronze.order_events/after.status`) vào log sự kiện.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

Trong `results/audit.jsonl` và `results/access.json`, `req-01` (`agent_north`, `read`, `orders_agent`, `NORTH`) được `ALLOW` với lý do `ALLOW_REGION` (`sql_calls = 1`, trả `1` hàng `O-1042` đã che email thành `n***@orders.invalid` và che số điện thoại thành `[PHONE]`), còn `req-03` (`agent_north`, yêu cầu vùng `SOUTH`) bị `DENY` với lý do `REGION_DENIED` (`sql_calls = 0`, `row_count = 0`). Trên tập kiểm công khai (`results/pii.json`), detector đạt `precision = 1.0`, `recall = 1.0` (`tp = 78, fp = 0, fn = 0`, `errors = []`); tuy nhiên với các cột như `full_name` hoặc chuỗi tự do ngoài mẫu regex, nhãn hợp đồng (`restricted` trong `contracts/customers.odcs.yaml`) vẫn bảo vệ bằng cách chặn projection từ bảng gốc và chỉ cho phép đọc qua view/chính sách vùng. Theo Luật 91/2025/QH15 (Điều 2 khoản 1, 11; Điều 3 khoản 2–4; Điều 14) và Nghị định 356/2025/NĐ-CP (Điều 3 khoản 1, 7, 11; Điều 9 khoản 2 điểm b–c), các trường `full_name`, `email`, `phone`, `national_id` và `customer_id` (liên kết được tới cá nhân) cần bảo vệ; view `serving.orders_agent` đáp ứng tốt việc thu hẹp cột, lọc vùng và che `email`/`delivery_note`, nhưng dữ liệu có `order_id` vẫn có thể hỗ trợ liên kết chéo nên cần kiểm soát quyền truy cập ở tầng gateway. Theo khuyến nghị tại `docs/LEGAL_NOTES.md`, bảng quarantine nên giới hạn lưu giữ tối đa `30 ngày` phục vụ đối soát và phát lại, sau đó xóa/hủy an toàn khi hết mục đích (trừ trường hợp hồ sơ vi phạm theo Điều 29 khoản 1 cần lưu tối thiểu 5 năm).
