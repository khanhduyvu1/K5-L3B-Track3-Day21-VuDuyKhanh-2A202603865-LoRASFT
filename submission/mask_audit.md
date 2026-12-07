# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Chỉ 37/1194 token (3,1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` của quyết định thứ 3 (`assign_vehicle`). System prompt, câu hỏi của người dùng, hai lượt tool call trước đó và toàn bộ `<tool_response>` đều nằm trong phần xám, nên model nhìn thấy chúng nhưng không bị chấm điểm trên chúng.
Tool result không được tính loss vì đó là dữ liệu do database trả về, không phải thứ model phải tự sinh. Nếu train trên nó, model sẽ học cách tự bịa observation (ví dụ tự viết ra danh sách xe) thay vì gọi tool rồi đọc kết quả thật.
Nếu dùng mode `everything` (1194/1194 token), gần như toàn bộ gradient sẽ đi vào việc chép lại system prompt và JSON của database, còn tín hiệu của quyết định cần học bị pha loãng hơn 30 lần.
`<|im_end|>` nằm trong phần mang loss để model học được lúc nào thì dừng. Kiểm tra prefix cho kết quả True ở dòng một-quyết-định. Nhưng khi render cả trajectory thì chỉ 1/4 lượt có prompt inference là prefix, vì chat template của Qwen3 render khối `<think>` khác nhau giữa lượt cuối và các lượt trước. Đó là lý do pipeline tách mỗi quyết định thành một dòng riêng.
