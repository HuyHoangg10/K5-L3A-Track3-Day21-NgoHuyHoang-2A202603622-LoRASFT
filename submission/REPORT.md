# LAB 21 · Báo cáo (1 trang)

## Trạng thái

**Đã xong (live, Kaggle T4):** 43 test pass; mask audit kèm nhận xét; train đủ; so sánh base vs adapted (k = 3) kèm regression contract SQL; export GGUF (f16, Q8_0, Q4_K_M) kiểm tra lại trên cùng task. **Link:** adapter đã upload Drive (bên dưới); GGUF không upload vì nặng.
Colab báo "No backend with GPU available" (hết T4) hai lần và GPU cục bộ (RTX 3050 Laptop 4 GB) không được nhận trong phiên làm việc, nên toàn bộ lần chạy chính thực hiện trên Kaggle. Trước đó có một smoke run 32 dòng trên CPU (chỉ để thử pipeline).

Nhóm: Ngô Huy Hoàng (cá nhân), MSSV 2A202603622, lớp L3A · Máy: Kaggle, 1 GPU Tesla T4 được dùng (fp16, torch 2.11.0+cu130), nhãn **live (Kaggle T4)** · Adapter: `adapters/n21-lora` (không commit)
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NgoHuyHoang-2A202603622-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter (LoRA, zip 37.7 MB): https://drive.google.com/file/d/1eAj1_ZtoCOJ3hs8ymR-Holze0nFyfTO-/view?usp=sharing · GGUF: không upload (file nặng, kết quả export có trong results/export.json) · Công cụ AI đã dùng: Claude Code (chạy lệnh, dựng notebook Kaggle, viết nháp nhận xét mask audit và báo cáo); số liệu chỉ lấy từ `results/` và `adapters/n21-lora/train_meta.json`.

## 1 · Mask audit
Trên dòng A-0002 (quyết định 3/4) chỉ 37/1194 token (3,1%) mang loss: khối `<tool_call>…</tool_call><|im_end|>` cuối. System prompt, câu người dùng và mọi `<tool_response>` là context, không mang loss, vì tool result là lời của database chứ không phải quyết định của model. Mode `everything` tính loss trên 100% token. Toàn bộ tập train: 34.400 / 1.118.648 token có loss (3,08%). Chi tiết: `submission/mask_audit.md`.

## 2 · Train
Config mặc định của repo: r=16, α=32, dropout 0.05, all-linear, lr 2e-4, 1 epoch, effective batch 8, seed 21, mask `last` · rows: 1040 (1058 lượt → 782 PASS → 727 sau khử trùng, tách theo `task_id`) · 130 step, 709,2 s (≈ 11,8 phút), fp16 trên Tesla T4 · 10.092.544 tham số huấn luyện / 606.142.464 · loss log 0,6455 (step 5) → 0,0046 (step 130) (`adapters/n21-lora/train_meta.json`).

## 3 · Base vs adapted trên cùng dev task IDs (k = 3, 60 dev task mỗi contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base zero (tool) | zero | 0.07 | 15714 |
| base (prompt tốt nhất, tool) | few | 0.25 | 14207 |
| adapted (tool) | zero | 0.95 | 3453 |
| regression: contract SQL (B) | base → adapted | 0.17 → 0.20 (Δ +0.03) | 1816 → 1536 |

Kết luận: adapter vượt prompt tốt nhất của base (few-shot) trên contract được train: pass^k 0.25 → 0.95 và ít token hơn trên mỗi task giải được (14207 → 3453), kể cả khi prompt của adapter là zero-shot. Trên contract SQL không train, adapter không làm hỏng (0.17 → 0.20), nhưng chênh lệch 0.03 trên 60 task nằm trong nhiễu nên không kết luận là cải thiện.

## 4 · Export
Đo trên lát 30 task (`--limit 30`, cổng 8090), cùng task id với bản HF (`same_task_ids: true`), chat template có trong GGUF (`template_in_gguf: true`), `template_kwargs_sent: true`.

| file | MB | pass^k | pass^1 |
|---|---|---|---|
| trước export (HF, cùng 30 task) | — | 0.97 | 0.98 |
| GGUF f16 | 1198,2 | 0.97 | 0.99 |
| GGUF Q8_0 | 639,4 | 0.97 | 0.99 |
| GGUF Q4_K_M | 396,7 | 0.80 | 0.86 |

Q8_0 giữ nguyên chất lượng so với bản HF; Q4_K_M nhỏ hơn ~38% nhưng mất 0.17 pass^k trên lát này.

## 5 · Điều chúng tôi chưa chắc
Một seed, k = 3, 60 dev task mỗi contract, một lần chạy; export chỉ đo trên 30 task nên sai số lớn (một task đổi kết quả làm pass^k lệch ~0.03). Bước so sánh gặp CUDA OOM ở batch mặc định 16 nên chạy lại với `--batch 8` (`logs/compare.log`, `logs/compare_batch8.log`); batch eval không đổi kết quả định nghĩa nhưng đây là điểm khác mặc định. Kaggle cấp 2 GPU T4 nhưng chỉ 1 thiết bị được dùng. Số liệu liệt kê ở đây là copy từ `results/compare.json`, `results/export.json` và `train_meta.json`, không sửa tay. Nhận xét mask audit do trợ lý AI viết nháp từ output thật của script.
