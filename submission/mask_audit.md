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

Trong 1194 token của task A-0002 (quyết định 3/4), chỉ 37 token (3,1%) được tính loss: lệnh gọi assign_vehicle gán xe XL-89 cho lô LX-0260, kèm token dừng <|im_end|>. Phần còn lại gồm system prompt, câu của khách, hai lần gọi tool trước và kết quả của chúng chỉ là context.

Tool result không được tính loss vì nó do database trả về, không phải model viết. Ví dụ, danh sách xe XL-89 và XL-87 là thứ model phải đọc để chọn xe; nếu tính loss lên đó, model sẽ học cách tự bịa ra danh sách xe.

Nếu dùng mode "everything", cả 1194 token đều mang loss, trong đó khoảng 97% không phải quyết định cần học. Loss có thể giảm đẹp nhờ chép lại prompt mà model vẫn gọi tool sai.

Khi render cả trajectory một lần, chỉ 1/4 lượt có prompt khớp với lúc inference, vì khối think rỗng chỉ xuất hiện ở lượt cuối. Do đó lab tách mỗi quyết định thành một dòng train riêng để prompt lúc train và lúc chạy giống nhau.
