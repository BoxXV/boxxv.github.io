# Series "Tự huấn luyện mô hình AI nhỏ" (blog boxxv.github.io)

Tạo ngày 2026-11-15, 6 bài trong `_posts/`, `series: "Tự huấn luyện mô hình AI nhỏ"`, `series_order` 1 đến 6, category "Trí tuệ nhân tạo & Dữ liệu", giờ đăng 08:00 đến 08:50 +0700.

| # | File | Nội dung |
|---|---|---|
| 1 | `2026-11-15-tu-huan-luyen-ai-nho-1-tong-quan.md` | Khái niệm, mốc VRAM, kỹ thuật giảm VRAM, môi trường, quy trình (mermaid), bảng tóm tắt |
| 2 | `...-2-tts-voice-clone-asr.md` | Fine-tune F5-TTS-Vietnamese, Piper từ đầu, LoRA Whisper large-v3-turbo, Conformer-CTC (NeMo) từ đầu |
| 3 | `...-3-ocr.md` | LoRA VLM (Qwen3.5 2B/4B, Unsloth), VietOCR từ đầu + trdg |
| 4 | `...-4-mo-hinh-ngon-ngu-nho-slm.md` | QLoRA Gemma 4 E4B/E2B (Unsloth), GPT 34M tham số từ đầu |
| 5 | `...-5-tao-sinh-hinh-anh.md` | LoRA FLUX.2 klein 4B (AI-Toolkit), SDXL cho 8 GB, DDPM 64px từ đầu |
| 6 | `...-6-du-lieu-bang-va-chuoi-thoi-gian.md` | LightGBM + Optuna, TabPFN, AutoGluon, fine-tune Chronos-2, NHITS từ đầu |

## Quyết định đã chốt với người dùng
- Ưu tiên ví dụ tiếng Việt.
- Mốc VRAM: 8 GB trở xuống cho bài toán dễ, 12 đến 16 GB cho bài toán khó.
- Mỗi bài có cả hai đường từng bước: fine-tune và huấn luyện từ đầu, chi tiết ngang nhau.
- Mức code: lệnh + đoạn code chính. Code CHƯA chạy thử trên GPU (đã ghi rõ trong từng bài).

## Quy ước viết
- Khuôn mỗi bài: Technical stack (bảng) → Dữ liệu đầu vào → Bảng các cách làm dễ đến khó kèm VRAM → Từng bước fine-tune → Từng bước từ đầu → Lưu ý quan trọng → Nguồn tham khảo.
- Tiêu đề `##` không dùng dấu câu đặc biệt để anchor mục lục đơn giản; mục lục sinh bằng script từ các `##`.
- Tránh `{{` và `{%` trong code (Liquid), không dùng gạch ngang dài.
- Link nội bộ: `/2026/11/15/<slug>/`.

## Điểm cần kiểm tra lại khi cập nhật
- Tên model id suy theo quy luật, chưa xác minh: `unsloth/gemma-4-E4B-it`, `unsloth/Qwen3.5-4B` (và 2B), repo diffusers của FLUX.2 klein 4B, trường `arch` trong config AI-Toolkit.
- Chưa xác nhận PP-OCRv6 có tiếng Việt; VRAM fine-tune Chronos-2 (8 GB) và VieNeu-TTS LoRA là ước lượng.
- Gemma 4 E4B: tài liệu Unsloth ghi 10 GB ở phần mở đầu và 17 GB cho LoRA ở chỗ khác.
