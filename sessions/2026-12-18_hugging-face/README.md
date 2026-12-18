# Hugging Face 101

- **Speaker:** Hoàng Minh Đức ([@hmd-dsai](https://github.com/hmd-dsai))
- **Ngày:** 2026-12-18

## Tóm tắt

Buổi này giới thiệu Hugging Face, "GitHub của AI": ba loại repo trên Hub (model, dataset, Space), cách đọc một trang model trước khi dùng và các thư viện hay gặp. Phần thực hành trên Colab dùng `pipeline` cho vài tác vụ có sẵn, rồi chat với LLM Qwen và tìm hiểu tokenizer, chat template bên trong.

## Slide

- Bản PDF: [slides.pdf](slides.pdf)

## Notebook / code

- [notebooks/codelab.ipynb](notebooks/codelab.ipynb) ([mở trên Colab](https://colab.research.google.com/github/HUST-GDSC/tech-sharing-data-ai/blob/main/sessions/2026-12-18_hugging-face/notebooks/codelab.ipynb)): phân loại cảm xúc, điền từ, nhận diện ảnh bằng `pipeline`; chat với Qwen2.5, tokenizer và chat template; phần tự nghịch với Gemma 4, Qwen3 và dataset IMDB. Nên chọn runtime T4 GPU.

## Tài liệu tham khảo

- [Hugging Face Learn](https://huggingface.co/learn): các khoá học miễn phí của Hugging Face, nên bắt đầu từ [LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)
- [Hub documentation](https://huggingface.co/docs/hub): tài liệu về Models, Datasets, Spaces
- [State of Open Source on Hugging Face: Fall 2026](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026): nguồn số liệu về quy mô của Hub trong slide
