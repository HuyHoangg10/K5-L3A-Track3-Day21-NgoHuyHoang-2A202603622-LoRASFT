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

Trong dòng A-0002 (quyết định 3/4), chỉ 37 trên 1194 token (3,1%) mang loss: đúng khối `<tool_call>{"name": "assign_vehicle", ...}</tool_call><|im_end|>` mà model phải sinh ra. System prompt, câu của người dùng, các lượt tool-call trước đó và cả hai `<tool_response>` (kết quả `get_shipment` và `find_vehicles`) đều là context xám, chỉ để model đọc chứ không bị chấm. Tool result không được tính loss vì đó là lời của thế giới (database), không phải quyết định của model; nếu train lên nó thì model học cách tự bịa observation thay vì gọi tool rồi đọc kết quả thật. Ở mode `everything` mọi token (1194/1194, 100%) bị tính loss, kể cả system prompt và tool result, nên gradient bị loãng vào phần không phải là hành vi cần học và model còn bị dạy sinh ra cả `<tool_response>`. Kiểm tra prefix cho thấy prompt lúc inference là prefix của text train ở lượt cuối (True), nhưng khi render cả trajectory chỉ 1/4 lượt đúng prefix: với các lượt giữa, template Qwen3 thêm khối `<think></think>` rỗng vào prompt inference mà text lịch sử không có, nên chúng tôi chỉ train theo kiểu mỗi quyết định một dòng (mỗi dòng được render lại từ đầu) thay vì train cả trajectory trong một chuỗi.
