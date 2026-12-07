# KAGGLE_HANDOFF · train live trên Kaggle (GPU miễn phí)

Dùng khi Colab hết T4 và GPU local không dùng được. Notebook: `notebooks/Lab21_kaggle.ipynb` (cùng các bước với `Lab21_colab.ipynb`, đã bỏ ô Colab-only).
Mọi kết quả chạy trên Kaggle là **live** (adapter do bạn train). Ghi trong REPORT: "live (Kaggle, GPU T4)", không dùng nhãn `recorded`.

## 6 bước

1. **Xác minh số điện thoại** cho tài khoản Kaggle (kaggle.com → ảnh đại diện → Settings → Phone verification). Không xác minh thì không bật được Internet và không dùng được GPU.
2. **Đưa notebook vào Kaggle.** Cách chắc chắn: Create → New Notebook → File → Import Notebook → Upload, chọn file `notebooks/Lab21_kaggle.ipynb` trong repo local.
   Cách thay thế sau khi file đã được push lên GitHub: dùng mục import từ GitHub nếu menu của bạn có, với URL
   `https://github.com/HuyHoangg10/K5-L3A-Track3-Day21-NgoHuyHoang-2A202603622-LoRASFT/blob/main/notebooks/Lab21_kaggle.ipynb`
   (tên mục menu có thể khác tùy phiên bản giao diện Kaggle).
3. **Bật GPU và Internet** ở panel Settings bên phải: Accelerator = **GPU T4 x2** (không chọn P100), Internet = **On**. Persistence để mặc định.
4. **Chạy toàn bộ.** Khuyến nghị: **Save Version → Save & Run All (Commit)** để chạy nền, đóng tab vẫn chạy (giới hạn 12 giờ mỗi phiên). Hoặc Run → Run All nếu muốn xem trực tiếp (phiên tương tác có thể bị ngắt khi không hoạt động).
   Ô đầu kiểm tra Internet và dừng nếu chưa bật; ô 3 dừng nếu torch không thấy CUDA. Các bước 3 và 4 lỗi sẽ không làm notebook dừng, để vẫn nén được những gì đã có.
5. **Tải kết quả.** Chạy xong, mở tab **Output** của notebook (hoặc của bản đã Save Version) và tải `lab21_out.zip`. Ô cuối in kích thước zip và danh sách file. Mặc định zip bỏ file `n21-f16.gguf` (~1,2 GB); đặt `INCLUDE_F16 = True` ở ô cuối nếu cần.
6. **Giải nén vào repo local** (PowerShell thường):
   ```powershell
   cd D:\learning\vin_uni\lab21-lora-sft\K5-L34-Track3-Day21-LoRA-SFT-Lab-Student
   Expand-Archive "$env:USERPROFILE\Downloads\lab21_out.zip" -DestinationPath . -Force
   ```
   Zip chứa `adapters/n21-lora/`, `results/` (gồm `run_notes_kaggle.json` ghi OOM fallback nếu có, thời gian từng bước), `logs/` (đã gitignore) và `out/*.gguf`.
   Rồi báo lại cho Claude để điền `submission/REPORT.md` từ `results/` và chạy `python verify.py`.

## Rủi ro cần biết

- **Hạn mức GPU Kaggle** khoảng 30 giờ GPU mỗi tuần; một lần chạy đầy đủ có thể mất vài giờ (bước 3 là lâu nhất).
- **OOM:** T4 16 GB dư cho Qwen3-0.6B, nhưng nếu OOM notebook tự chạy lại với `--batch 1` (train) hoặc `--batch 8` (so sánh) và ghi vào `run_notes_kaggle.json`. Ghi các thay đổi này vào REPORT nếu xảy ra.
- **Bước 4 (export):** dùng bản llama.cpp b12977 CUDA 12.8 tải tự động; nếu bản này không chạy được trên driver Kaggle thì `logs/export.log` ghi lỗi chính xác, hãy chép lỗi đó vào REPORT thay vì bỏ qua.
- Tải adapter/GGUF lên Drive hoặc HF là việc của bạn; không commit chúng vào repo.
