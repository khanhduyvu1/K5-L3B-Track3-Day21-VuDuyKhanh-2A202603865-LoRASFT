# Data card · thí nghiệm phụ đường tự do (bài chính là LogiX, xem REPORT §6)

## Dữ liệu train
- Nguồn: bộ ví dụ tổng hợp có sẵn trong repo lab, sinh bằng `examples/free/make_orders.py` (seed 21, 240 dòng): tin nhắn đặt hàng tiếng Việt → một object JSON `{san_pham, so_luong, tinh, giao_nhanh}`. Không sinh bằng model. Đây là bộ ví dụ của GV, nhóm không tự thu thập dữ liệu (ghi rõ để không bị hiểu nhầm là dữ liệu riêng).
- License, quyền dùng: sinh từ template trong repo lab, không có khách hàng, shop hay địa chỉ thật, nên được dùng tự do trong khuôn khổ lab.
- Số example → số row: 210 → 210 (mask `last`, mỗi example một lượt assistant) · token p50 / p95: 121 / 127 · share được tính loss: 30.8%
- Đã làm sạch gì, bỏ gì, vì sao: không lọc gì thêm (0 dòng bị bỏ, dòng dài nhất 130 token < max-length 1536). Có một lỗi của bộ sinh: template `đặt hàng: {p} x{n}` dính số lượng viết bằng chữ vào chữ "x" (ví dụ "sạc dự phòng xhai", "xbốn"). Nhóm giữ nguyên lỗi này và ghi lại ở mục điểm mù bên dưới.

## Benchmark
- Đo cái gì, vì sao quan trọng với nhóm: trích đơn hàng từ tin nhắn chat thành JSON đúng schema. Đây là dạng việc có cấu trúc, có đáp án duy nhất, nên dùng để xem LoRA có thay được few-shot prompt (rẻ hơn về token) mà không mất độ chính xác hay không.
- Nguồn và số item: 30 item dev tách từ cùng bộ sinh (`data/custom/dev.jsonl`, 15% số group) · scorer: `json` (mọi key của đáp án phải có trong JSON đầu tiên của câu trả lời, với cùng giá trị; được phép thừa key) · ngưỡng PASS: score = 1 (khớp đủ 4 key).
- Vì sao benchmark là held-out: tách theo `group` = (template, sản phẩm), seed 21. Overlap exact / near / group = 0 / 0 / 0 (`results/free_check.json`, `results/compare.json`). Giới hạn: 4 template có trong dev (tpl0–tpl3) đều cũng có trong train, chỉ khác sản phẩm hoặc tỉnh. Vì vậy đây là held-out trong cùng phân phối template, không phải trên cách diễn đạt mới.
- Scorer có thể sai ở đâu (đúng mà bị chấm sai, sai mà vẫn qua):
  - So khớp chuỗi chính xác, nên "cần thơ" khác "Cần Thơ": một câu trả lời đúng ý nhưng sai hoa thường vẫn bị chấm FAIL.
  - Thừa key vẫn PASS, nên model bịa thêm trường cũng không bị phạt.
  - Chỉ đọc JSON đầu tiên: nếu model in hai object mà object đầu đúng thì vẫn qua.
  - Các item lỗi do bộ sinh ("xhai", "xbốn") đo khả năng đoán số lượng từ một chuỗi hỏng chứ không phải khả năng trích đơn. Hai item ord-0005 và ord-0230 là nơi cả base và adapted đều sai.

## Regression
- Đo thứ gì không được train: LogiX text-to-SQL dev (60 task, prompt few-shot giống nhau, chỉ khác adapter), là mặc định của lab. Contract này yêu cầu đúng một khối ```sql```, khác hẳn định dạng "chỉ in JSON trần" mà adapter được train.
