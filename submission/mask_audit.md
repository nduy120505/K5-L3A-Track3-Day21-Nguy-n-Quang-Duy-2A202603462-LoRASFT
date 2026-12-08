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

Ở row mẫu (task A-0002, quyết định 3/4) chỉ 37 / 1194 token (≈ 3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` gọi `assign_vehicle`. Toàn bộ system prompt, câu của người dùng, các lượt gọi tool trước đó và mọi `<tool_response>` đều nằm trong phần xám, nên model chỉ học *quyết định tiếp theo* khi đã thấy context. Tool result không được tính loss vì đó là dữ liệu do thế giới (database) trả về chứ không phải lời của model; nếu train lên nó, model sẽ học cách tự bịa observation (ví dụ tự sinh ra danh sách xe) thay vì gọi tool và đọc kết quả thật. Nếu dùng mode `everything`, cả 1194 token đều mang loss (gấp ~32 lần), gradient bị chi phối bởi việc chép lại prompt/schema và tool result lặp lại giữa các row, còn tín hiệu cho quyết định đúng bị pha loãng. Dòng "1/4 lượt có prefix đúng" cho thấy chat template của Qwen3 render lịch sử khác với lúc inference (khối `<think></think>` rỗng chỉ xuất hiện ở lượt assistant cuối), nên mỗi quyết định phải là một row riêng, cắt đúng tại lượt cuối, thì prompt inference mới là prefix của text training.
