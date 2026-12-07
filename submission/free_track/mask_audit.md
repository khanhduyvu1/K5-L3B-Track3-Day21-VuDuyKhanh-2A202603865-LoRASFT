# Mask audit · đường tự do · examples/free/orders.jsonl · row ord-0000

## Phần được tính loss (37 / 122 token)

```text
{"san_pham": "giày chạy", "so_luong": 4, "tinh": "Hải Phòng", "giao_nhanh": false}<|im_end|>
```

## Phần chỉ là context (trích)

```text
<|im_start|>system
Trích đơn hàng từ tin nhắn thành đúng một JSON: {"san_pham": str, "so_luong": int, "tinh": str, "giao_nhanh": bool}. Không giải thích.<|im_end|>
<|im_start|>user
cho e đặt bốn cái giày chạy nha, địa chỉ Hải Phòng. giao thường là được<|im_end|>
<|im_start|>assistant
<think>

</think>



```

| Kiểm tra | Kết quả |
|---|---|
| examples → rows | 210 → 210 (mask last) |
| tokens per row (p50 / p95 / max) | 121 / 127 / 130 |
| supervised share of all tokens | 30.8% |
| rows skipped | 0 |
| this row: supervised tokens | 37 / 122 |
| tool results supervised? | False |
| benchmark | 30 items · scorer json |
| overlap train ↔ bench (exact / near / same group) | 0 / 0 / 0 |

## Nhận xét của bạn

Dữ liệu là bộ ví dụ tổng hợp `examples/free/orders.jsonl` (240 tin nhắn đặt hàng sinh từ 6 template, seed 21). Nó được tách theo `group` (template × sản phẩm) thành 210 dòng train và 30 item dev.
Với mask `last`, loss chỉ rơi vào câu trả lời của assistant: đúng một object JSON kèm `<|im_end|>` (37/122 token ở dòng mẫu, 30,8% trên toàn bộ dữ liệu). System prompt, tin nhắn của khách và khối `<think></think>` rỗng chỉ là context. Model phải đọc chúng nhưng không cần học cách sinh lại chúng.
Tỉ lệ token mang loss cao hơn nhiều so với LogiX (3,1%), vì mỗi dòng chỉ có một lượt hỏi đáp ngắn và không có tool result. Dữ liệu này không có lượt `tool` nào, nên câu hỏi tool result có bị tính loss không không áp dụng (kết quả kiểm tra: False).
Overlap exact / near / group giữa train và benchmark đều bằng 0. Tuy vậy, held-out ở đây chỉ là theo cặp (template, sản phẩm): cả 4 template xuất hiện trong dev (tpl0–tpl3) đều cũng có trong train, chỉ khác sản phẩm hoặc tỉnh, nên benchmark đo khả năng tổng quát trong cùng một phân phối template chứ không đo trên cách diễn đạt mới.
