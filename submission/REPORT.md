# LAB 21 · Báo cáo (1 trang)

## Trạng thái (cập nhật khi có commit mới)

**Đã xong:** 43 test pass (`python -m pytest -q tests`); mask audit kèm nhận xét (`submission/mask_audit.md`, `results/mask_audit.json`); smoke run pipeline (32 dòng, 4 bước) trên **CPU**; `COLAB_HANDOFF.md` (cách train live trên Colab T4).
**Chưa có:** train đủ, so sánh base vs adapted (bước 3), regression contract B, export GGUF (bước 4). Lý do: Colab báo "No backend with GPU available" (hết T4) hai lần, và GPU cục bộ (RTX 3050 Laptop 4 GB) không được nhận trong phiên làm việc nên không train được ngoài CPU. Repo này không kèm adapter recorded của GV. Kết quả sẽ được bổ sung bằng các commit sau trong cùng repo. Mọi ô dưới đây ghi "CHƯA CÓ" là chưa đo, không phải số 0.

Nhóm: Ngô Huy Hoàng (cá nhân), MSSV 2A202603622, lớp L3A · Máy: CPU cho smoke run; bản train đủ: CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung · Adapter: CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NgoHuyHoang-2A202603622-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: TODO: <link> · Công cụ AI đã dùng: Claude Code (chạy lệnh, sửa môi trường Windows, viết nháp nhận xét mask audit và báo cáo); số liệu chỉ lấy từ `results/` hoặc `adapters/n21-lora-smoke/train_meta.json`.

## 1 · Mask audit
Trên dòng A-0002 (quyết định 3/4) chỉ 37/1194 token (3,1%) mang loss: khối `<tool_call>…</tool_call><|im_end|>` cuối. System prompt, câu người dùng và mọi `<tool_response>` là context, không mang loss, vì tool result là lời của database chứ không phải quyết định của model. Mode `everything` tính loss trên 100% token. Chi tiết: `submission/mask_audit.md`.

## 2 · Train
Config mặc định của repo: r=16, α=32, all-linear, lr 2e-4, 1 epoch · rows: CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung · thời gian: CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung.
Chỉ có smoke run (32 dòng, 4 bước, CPU fp32): 10.092.544 tham số huấn luyện, train_loss 0,6816, 39,8 phút (`adapters/n21-lora-smoke/train_meta.json`, adapter không commit). Pipeline lọc dữ liệu theo script của repo: 1058 lượt → 782 PASS → 727 sau khử trùng, tách theo `task_id` (script `assert` task dev không vào train). Smoke chỉ kiểm tra pipeline, không dùng để kết luận chất lượng.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, mặc định của repo)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung | CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung | CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung |
| adapted | zero | CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung | CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung |
| regression: contract còn lại | base → adapted | CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung | |

Kết luận: CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung |
| GGUF Q8_0 / Q4_K_M | CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung | CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung |

CHƯA CÓ – đang chờ GPU (Colab hết T4, GPU máy cục bộ không nhận); sẽ bổ sung

## 5 · Điều chúng tôi chưa chắc
Chưa có phép đo base vs adapted nên chưa có kết luận nào về việc fine-tune có thắng prompt tốt nhất hay không. Khi có kết quả: một seed, k = 3, 60 dev task mỗi contract, một máy; export đo trên lát 30 task. Nhận xét mask audit do trợ lý AI viết nháp từ output thật của script; số liệu không được sửa tay.