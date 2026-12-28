# Lab 03 — Hugging Face: sentiment analysis và fine-tuning

Lab này gồm hai phần. Phần đầu dùng pipeline có sẵn của Hugging Face để phân tích cảm xúc một câu. Phần sau fine-tune một mô hình pretrained cho bài toán phân loại văn bản nhị phân.

## Mục lục

* [Thông tin chung](#thông-tin-chung)
* [Mục tiêu học tập](#mục-tiêu-học-tập)
* [Kiến thức nền cần nắm](#kiến-thức-nền-cần-nắm)
* [Nội dung đề bài](#nội-dung-đề-bài)
* [Dữ liệu](#dữ-liệu)
* [Các bước thực hiện](#các-bước-thực-hiện)
* [Sản phẩm cần nộp](#sản-phẩm-cần-nộp)
* [Tiêu chí nghiệm thu](#tiêu-chí-nghiệm-thu)
* [Câu hỏi thảo luận](#câu-hỏi-thảo-luận)
* [Tài liệu tham khảo](#tài-liệu-tham-khảo)
* [Cấu trúc thư mục](#cấu-trúc-thư-mục)

## Thông tin chung

| Nội dung | Mô tả |
| --- | --- |
| Lab | Lab 03 |
| Chương | Chương 4 — Fine-tune Models and Training Algorithms |
| Practice | Practice 3 — Get started with Hugging Face |
| Bài toán | Phân tích cảm xúc; phân loại văn bản nhị phân |
| Dữ liệu | IMDb (25.000 mẫu train, 25.000 mẫu test) |
| Công cụ | Python, transformers, datasets, evaluate |
| Notebook | `huggingface_sentiment.ipynb` (trống, chưa có mã nguồn) |
| Nguồn đề | `Tài liệu DL/Chapter 4 - FINE-TUNE MODELS AND TRAINING ALGORITHMS-3.pdf`, trang Practice 3 |
| Đề bài đầy đủ | [description_lab_03.md](description_lab_03.md) |
| Presentation | [presentation_lab_03.md](presentation_lab_03.md) |

## Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Cài và dùng thư viện `transformers`.
2. Dùng pipeline có sẵn để phân tích cảm xúc một câu.
3. Hiểu tokenizer: token, input ids, attention mask.
4. Nạp bộ dữ liệu văn bản bằng thư viện `datasets`.
5. Tiền xử lý văn bản cho mô hình Transformer.
6. Fine-tune mô hình pretrained bằng `TrainingArguments` và `Trainer`.
7. Đánh giá mô hình bằng thư viện `evaluate`.

## Kiến thức nền cần nắm

* Kiến trúc Transformer ở mức khái niệm: self-attention, encoder.
* Vai trò của tokenizer và độ dài tối đa của chuỗi token.
* Fine-tuning là gì và vì sao hiệu quả khi dữ liệu nhỏ.
* Optimizer, learning rate, số epoch trong `TrainingArguments`.
* Metric phân loại: accuracy, F1.

## Nội dung đề bài

**Exercise 1 — Sentiment Analysis with Hugging Face**

1. Cài thư viện transformers.
2. Dùng mô hình sentiment analysis pretrained từ Hugging Face Hub.
3. Tokenize một câu mẫu.
4. Thực hiện sentiment analysis trên câu đó.

**Exercise 2 — Finetuning a Pretrained Model for Binary Text Classification**

1. Cài transformers, datasets, evaluate.
2. Nạp một bộ dữ liệu đơn giản cho phân loại văn bản nhị phân.
3. Nạp mô hình pretrained và tokenizer của nó.
4. Tiền xử lý dữ liệu cho phù hợp với mô hình.
5. Định nghĩa training arguments.
6. Tạo đối tượng Trainer và fine-tune mô hình.
7. Đánh giá mô hình sau fine-tune.

Yêu cầu chi tiết (tên mô hình, tham số tokenize, tham số huấn luyện, metric) nằm trong [description_lab_03.md](description_lab_03.md).

## Dữ liệu

* Bộ dữ liệu: IMDb, đánh giá phim tiếng Anh, hai nhãn positive và negative.
* Kích thước: 25.000 mẫu train, 25.000 mẫu test, thêm 50.000 mẫu unsupervised.
* Thư mục local: `data/imdb/` gồm `train-00000-of-00001.parquet`, `test-00000-of-00001.parquet`, `unsupervised-00000-of-00001.parquet`.
* Tải từ Google Drive: [lab03-imdb](https://drive.google.com/drive/folders/1hxAlW6DrKHhHkTzwohY2zYgMO7OhxLir).
* Nguồn gốc: `https://huggingface.co/datasets/stanfordnlp/imdb`.
* Cách dùng: đặt 3 file parquet vào `data/imdb/`, giữ nguyên tên file; nạp bằng `datasets`.

## Các bước thực hiện

**Exercise 1**

1. Cài `transformers`, ghi lại phiên bản.
2. Chọn mô hình sentiment pretrained, ghi rõ tên trên Hub.
3. Viết câu mẫu, tokenize và in số token, input ids, attention mask.
4. Chạy pipeline, in nhãn và điểm số.
5. Thử vài câu khác nhau, ghi nhận xét.

**Exercise 2**

1. Nạp bộ dữ liệu, nêu số mẫu, số lớp, tỉ lệ chia.
2. Kiểm tra dữ liệu: nhãn, độ dài văn bản, mẫu trùng.
3. Chọn mô hình pretrained phù hợp văn bản tiếng Anh, nạp tokenizer và mô hình với 2 lớp ra.
4. Tokenize toàn bộ dữ liệu với truncation và padding. Ghi rõ `max_length`.
5. Khai báo `TrainingArguments`: learning rate, batch size, số epoch, evaluation strategy, thư mục output, seed.
6. Tạo `Trainer`, huấn luyện, ghi lại loss và metric trên validation từng epoch.
7. Đánh giá trên test bằng accuracy và F1.
8. (Khuyến khích) So sánh 2 cấu hình và lập bảng kết quả.

## Sản phẩm cần nộp

| Sản phẩm | Nơi đặt |
| --- | --- |
| Notebook hoặc mã nguồn cho cả hai exercise | `huggingface_sentiment.ipynb` |
| Báo cáo: mô hình, dữ liệu, tiền xử lý, siêu tham số, bảng kết quả, nhận xét | `report/index.html`, `report/assets/` |
| Kết quả đánh giá trên test và ví dụ dự đoán | `output/` |
| Đồ thị loss và metric | `output/` |
| Mô hình đã fine-tune hoặc link tới mô hình | `output/` |

## Tiêu chí nghiệm thu

* Exercise 1 chạy được: tokenize câu mẫu và cho ra nhãn cảm xúc kèm điểm số.
* Exercise 2 chạy được từ đầu đến cuối: nạp dữ liệu, tokenize, huấn luyện bằng `Trainer`, đánh giá trên test.
* Báo cáo ghi rõ tên mô hình, tokenizer, bộ dữ liệu, cách chia dữ liệu và mọi siêu tham số.
* Có metric trên tập test (accuracy, F1).
* Không dùng tập test trong quá trình chọn mô hình.

## Câu hỏi thảo luận

1. Tokenizer làm gì với một câu văn bản? Vì sao cần attention mask?
2. Pipeline khác tự gọi tokenizer và model ở điểm nào?
3. Vì sao phải truncation và padding khi xử lý văn bản dài?
4. `Trainer` quản lý những việc gì trong vòng huấn luyện?
5. Fine-tuning một mô hình pretrained có lợi gì so với huấn luyện từ đầu khi dữ liệu nhỏ?

## Tài liệu tham khảo

* Hugging Face fine-tuning: https://huggingface.co/docs/transformers/en/training#fine-tune-a-pretrained-model
* Sentiment analysis blog: https://huggingface.co/blog/sentiment-analysis-python
* IMDb dataset: https://huggingface.co/datasets/imdb
* Kaggle sentiment analysis: https://www.kaggle.com/code/gauravduttakiit/sentiment-analysis-using-hugging-face
* Kaggle fine-tuning BERT: https://www.kaggle.com/code/neerajmohan/fine-tuning-bert-for-text-classification
* [Đề bài chi tiết](description_lab_03.md)
* [Presentation](presentation_lab_03.md)

## Cấu trúc thư mục

```text
lab03/
├── README.md
├── description_lab_03.md
├── presentation_lab_03.md
├── huggingface_sentiment.ipynb
├── data/imdb/            # 3 file parquet (không đưa vào Git)
├── report/
│   ├── index.html
│   └── assets/
└── output/               # kết quả thực nghiệm (đưa vào Git)
```

## Trạng thái

Đề bài đã có. Notebook trống. Báo cáo là khung trang. Chưa có kết quả thực nghiệm.
