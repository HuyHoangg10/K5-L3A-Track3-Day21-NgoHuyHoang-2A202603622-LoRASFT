# LAB 21 · Báo cáo (1 trang)

> TRẠNG THÁI: bản nháp chưa nộp được. Mục 3 và 4 chưa có số vì chưa có adapter train đủ (xem `COLAB_HANDOFF.md`). Không có số nào dưới đây ngoài những số đọc từ `results/` hoặc `adapters/n21-lora-smoke/train_meta.json`.

Nhóm: [điền tên thành viên, xem TEAM.md] · Máy: CPU (RTX 3050 Laptop 4 GB không dùng được lúc train, xem COLAB_HANDOFF.md); bản train đủ: [điền: Colab T4 / GPU] · Adapter: [điền: live do nhóm train / recorded của GV]
Đường: LogiX · Model: Qwen3-0.6B
Repo: [điền tên repo theo SUBMISSION.md] · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: Claude Code (chạy lệnh, sửa môi trường Windows, viết nháp nhận xét mask audit và báo cáo); số liệu chỉ lấy từ `results/`.

## 1 · Mask audit
Trên dòng A-0002 (quyết định 3/4) chỉ 37/1194 token (3,1%) mang loss: khối `<tool_call>…</tool_call><|im_end|>` cuối. System prompt, câu người dùng và mọi `<tool_response>` là context, không mang loss, vì tool result là lời của database chứ không phải quyết định của model. Mode `everything` tính loss trên 100% token. Chi tiết: `submission/mask_audit.md`.

## 2 · Train
Config mặc định của repo: r=16, α=32, all-linear, lr 2e-4, 1 epoch · rows: [điền số, run train đủ] · thời gian: [điền số, run train đủ] phút.
Chỉ có smoke run (32 dòng, 4 bước, chạy trên CPU fp32): 10.092.544 tham số huấn luyện, train_loss 0,6816, 39,8 phút (`adapters/n21-lora-smoke/train_meta.json`). Smoke chỉ kiểm tra pipeline, không dùng để kết luận chất lượng.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết sau khi có results/compare.json]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết sau khi có results/export.json]

## 5 · Điều chúng tôi chưa chắc
Chưa có phép đo base vs adapted. Khi có: một seed, k = 3, chỉ 60 dev task mỗi contract, một máy; export đo trên lát 30 task. Lúc train, GPU local bị chặn quyền truy cập trong phiên làm việc nên không có số live local.