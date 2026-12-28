# Lab 03 — Hugging Face: sentiment analysis và fine-tuning

| Nội dung | Mô tả |
| --- | --- |
| Chương | Chương 4 — Fine-tune Models and Training Algorithms |
| Practice | Practice 3 — Get started with Hugging Face |
| Dữ liệu | Bộ dữ liệu phân loại văn bản nhị phân do sinh viên chọn (ví dụ: IMDb) |
| Công cụ | Python, Hugging Face transformers, datasets, evaluate |
| Trạng thái | Đề bài |

## Mục tiêu

Làm quen thư viện Hugging Face. Dùng mô hình đã huấn luyện sẵn để phân tích cảm xúc một câu. Sau đó fine-tune một mô hình pretrained cho bài toán phân loại văn bản nhị phân.

## Nội dung đề bài

**Exercise 1 — Sentiment Analysis with Hugging Face**

1. Cài thư viện transformers.
2. Dùng mô hình sentiment analysis pretrained từ Hugging Face Hub.
3. Tokenize một câu mẫu.
4. Thực hiện sentiment analysis trên câu đó.

**Exercise 2 — Finetuning a Pretrained Model for Binary Text Classification**

1. Cài các thư viện cần thiết: transformers, datasets, evaluate.
2. Nạp một bộ dữ liệu đơn giản cho phân loại văn bản nhị phân.
3. Nạp mô hình pretrained và tokenizer của nó.
4. Tiền xử lý dữ liệu cho phù hợp với mô hình.
5. Định nghĩa training arguments.
6. Tạo đối tượng Trainer và fine-tune mô hình.
7. Đánh giá mô hình sau fine-tune.

## Sản phẩm cần nộp

* Mã nguồn hoặc notebook cho cả hai exercise.
* Báo cáo: mô hình đã dùng, dữ liệu, siêu tham số, kết quả đánh giá, nhận xét.
* Kết quả dự đoán thử trên vài câu mẫu.

## Tài liệu

* [Đề bài chi tiết](description_lab_03.md)
* [Presentation](../../presentations/presentation_lab_03.md)
* Hugging Face fine-tuning: https://huggingface.co/docs/transformers/en/training#fine-tune-a-pretrained-model
* Sentiment analysis blog: https://huggingface.co/blog/sentiment-analysis-python

## File code

* `huggingface_sentiment.ipynb`: notebook cua lab. Hien chi co ghi chu, chua co ma nguon.
