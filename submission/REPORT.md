# LAB 21 · Báo cáo (1 trang)

Nhóm: Vũ Duy Khánh (cá nhân) · Máy: Colab T4 cho bước 2–4; Mac M2 16GB chỉ chạy bước 1 (train trên MPS bị hệ thống kill vì hết bộ nhớ) · Adapter: live, tự train trên Colab T4
Đường: LogiX (thêm một thí nghiệm phụ ở đường tự do, xem §6) · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-VuDuyKhanh-2A202603865-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: Google Drive, thư mục `lab21/` gồm `n21-lora/` và `n21-Q4_K_M.gguf`: https://drive.google.com/drive/folders/1HL_NPuUdwIcpY6Jaj9qLgwyecAd6xEhj?usp=sharing · Công cụ AI đã dùng: Claude Code (dựng môi trường, đọc lỗi, soạn nháp văn bản; không tạo hay sửa số liệu, mọi số lấy từ `results/`)

## 1 · Mask audit
Chỉ khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối mang loss: 37/1194 token (3,1%, task A-0002, decision 3/4). System prompt, câu hỏi và mọi `<tool_response>` chỉ là context. Tool result bị loại vì đó là lời của database chứ không phải của model; train lên nó sẽ dạy model tự bịa observation. Mode `everything` thì đặt loss lên cả 1194 token, làm tín hiệu của quyết định bị pha loãng hơn 30 lần.

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, all-linear, lr 2e-4 (cosine, 10 bước warmup), 1 epoch, effective batch 8, fp16 trên T4 · rows: 1040 (1058 trajectory → 782 PASS → 727 sau khi khử trùng → 1040 dòng quyết định; 3,08% token mang loss) · 10,092,544 tham số train (1,67%) · 130 bước · thời gian: 11.6 phút.
Loss giảm từ 0.646 (bước 5) xuống 0.0039 (bước 130), và chạm khoảng 0.01 từ bước 30. Điều đó chỉ cho biết model chép lại 34k token quyết định của train rất giỏi, chứ không cho biết nó có làm đúng task dev chưa từng thấy hay không. Vì vậy không chọn hay đánh giá adapter theo loss; câu trả lời nằm ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

20 task dev đầu tiên của mỗi contract (`--limit 20`), cùng task IDs, cùng k = 3, temperature 0.7.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.35 | 10898 |
| adapted | zero | 0.95 | 3069 |
| regression: contract còn lại (SQL, few) | base → adapted | 0.15 → 0.30 | |

Base zero-shot chỉ đạt 0.15. Few-shot kéo lên 0.35 nhưng gấp đôi prompt (1921 so với 947 token mỗi call). Lỗi chính của base few là không đổi trạng thái xe (10 lượt), không gửi tin nhắn (5 lượt), và trả lời hay huỷ mà không gọi `get_shipment`.
Kết luận: trên contract tool-call, adapter thắng rõ prompt mạnh nhất của base: 0.95 so với 0.35 (19/20 so với 7/20 task pass cả 3 lượt). Nó cũng rẻ hơn khoảng 3.5 lần về token trên mỗi lượt giải được (3069 so với 10898), vì prompt không cần ví dụ và ít lượt hỏng. Hai lượt còn hỏng có cùng một lý do: quên đổi trạng thái xe. Regression không xấu đi: SQL với cùng prompt few-shot tăng từ 0.15 lên 0.30, và tỉ lệ đúng format tăng từ 0.62 lên 0.92. Tuy vậy, mức tăng này chỉ là 3 task, trên 20 task, nên tôi chỉ kết luận là "không thấy regression" chứ không kết luận adapter giúp SQL.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.95 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.95 |

Export không làm mất điểm. Q4_K_M nhỏ gấp 3 lần f16, vẫn giữ 0.95 trên cùng 20 task và chỉ sai một lượt (chọn xe truck thay vì van). f16 đạt 1.00, cao hơn HF, nhưng đó là nhiễu lấy mẫu (backend khác, seed khác, chênh 1 task) chứ không phải export làm model tốt hơn. Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự), và llama-server chạy với `--jinja` và `enable_thinking=false`. Không chạy Q8_0 và `--no-template-kwargs` vì giới hạn thời gian GPU.

## 5 · Điều chúng tôi chưa chắc
- **Ít task, một seed.** Chỉ có 20 task mỗi contract (không phải đủ 60), k=3, một lần train. Khoảng cách 0.95 so với 0.35 đủ lớn để tin, nhưng các chênh lệch nhỏ (SQL +0.15, f16 1.00 so với HF 0.95) nằm trong mức nhiễu.
- **20 task đầu không phải mẫu ngẫu nhiên.** Chúng có thể nghiêng về một số loại task nhất định.
- **Chạy hai phiên Colab.** Phiên đầu đã train một adapter LogiX (11.3 phút) nhưng bước 3 dừng sau `base-tool-zero` (60 task, pass^k 0.08), và adapter đó bị mất khi runtime hết. Kết quả ở §2–§4 lấy từ phiên thứ hai trên một tài khoản khác: train lại cùng config, cùng seed, rồi chạy bước 3–4 với `--limit 20`. Base zero ở phiên hai là 0.15 trên 20 task, khác với 0.08 trên 60 task, vì khác tập task.
- **Checker v3 vẫn có thể có lỗ.** Điểm chỉ tốt bằng checker; tôi không tự đọc lại các episode PASS bằng mắt.
- Mọi run đều có nhãn `live`: adapter do tôi tự train, và việc chấm chạy live trên Colab.

## 6 · Thí nghiệm phụ: đường tự do (dữ liệu mẫu `orders.jsonl`)
Phiên Colab đầu cũng đã chạy ô đường tự do (trích đơn hàng thành JSON, 210 dòng train, 30 item dev, overlap 0/0/0). Kết quả nằm trong `results/free_track/`, data card và mask audit trong `submission/free_track/`. Base few 0.87 so với adapted 0.93, export Q8_0/Q4_K_M giữ 0.93. Nhưng regression SQL rơi từ 0.13 xuống 0.00, vì cả 180/180 lượt đều thiếu khối ```sql```: adapter học thói quen "in kết quả trần, không bọc markdown" và mang nó sang contract khác. Đây là điểm trái ngược đáng chú ý với LogiX, nơi định dạng tool-call của adapter không làm hỏng SQL.
