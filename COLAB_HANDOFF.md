# COLAB_HANDOFF · train live trên Colab T4

Vì sao cần: máy local (RTX 3050 Laptop 4 GB) không train được trong phiên làm việc này (xem mục "Vì sao" ở cuối).
Smoke run 32 dòng trên CPU mất 39,8 phút (`adapters/n21-lora-smoke/train_meta.json`), nên train đủ trên CPU là không khả thi.

## A. Train + đo toàn bộ trên Colab (đơn giản nhất, mọi kết quả là `live`)

1. Mở https://colab.research.google.com → File → Upload notebook → chọn `notebooks/Lab21_colab.ipynb` (trong repo này).
2. Runtime → Change runtime type → **T4 GPU** → Save.
3. Chạy lần lượt từ trên xuống, các ô sau là bắt buộc: `0 · Clone + cài`, `Bước 2 · Train` (`--smoke` rồi train thật), `Bước 3 · So sánh`, `Bước 4 · Export`. Bỏ qua ô "Đường tự do".
   Không cần HF token (Qwen3-0.6B là public). Không dán khoá/token nào vào notebook.
4. Khi xong, ở ô cuối chạy để nén thứ cần mang về:
   ```python
   !zip -r lab21_out.zip adapters/n21-lora results out/*.gguf
   from google.colab import files; files.download("lab21_out.zip")
   ```
5. Trên máy local, giải nén vào repo (ghi đè `results/`, thêm `adapters/n21-lora/`):
   ```powershell
   cd D:\learning\vin_uni\lab21-lora-sft\K5-L34-Track3-Day21-LoRA-SFT-Lab-Student
   Expand-Archive "$env:USERPROFILE\Downloads\lab21_out.zip" -DestinationPath . -Force
   ```
6. Báo lại cho Claude để điền `submission/REPORT.md` từ `results/` mới và chạy `python verify.py`.
   Hoặc tự làm: điền REPORT, rồi `python verify.py`.

## B. Chỉ train trên Colab, đo lại ở local (chỉ khi local có GPU chạy được)

1. Làm bước 1–3 của mục A, nhưng ở bước 3 chỉ chạy ô `Bước 2 · Train`.
2. Tải thư mục adapter: `!zip -r n21-lora.zip adapters/n21-lora` rồi `files.download("n21-lora.zip")`.
3. Giải nén vào `adapters\n21-lora\` (phải có `adapter_config.json`).
4. Chạy lại ở local (venv đã có):
   ```powershell
   $env:PYTHONUTF8="1"; $env:USE_HUB_KERNELS="NO"
   .\.venv\Scripts\python.exe steps/3_compare.py --adapter adapters/n21-lora
   .\.venv\Scripts\python.exe steps/4_export.py --adapter adapters/n21-lora --limit 30
   ```
   Lưu ý: bước 4 trên Windows cần `llama-quantize` và `llama-server` bản b12977 (script chỉ tự tải trên Linux).

## Nhãn trung thực

- Adapter do nhóm train trên Colab/GPU của nhóm → `--label live` (mặc định). Không dùng `--label recorded`.
- Repo student không kèm adapter của GV (`adapters/` chỉ có `.gitkeep`). Nếu GV phát adapter riêng thì dùng `--label recorded`.

## Vì sao local không train được

Lúc cài đặt, `torch.cuda.is_available()` là True (RTX 3050 Laptop, 4 GB, compute 8.6). Sau khi phiên bị ngắt, `nvidia-smi` báo "insufficient permissions" và torch báo CUDA không khả dụng, nên smoke run rơi về CPU.
Nếu bạn mở PowerShell thường trên máy và `nvidia-smi` chạy bình thường, chạy local được; 4 GB VRAM sẽ sát giới hạn (đặt `--batch 1` nếu OOM).
