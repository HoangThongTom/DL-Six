# Description — Lab 03: Hugging Face: sentiment analysis và fine-tuning

## 1. Thông tin chung

| Nội dung | Mô tả |
| --- | --- |
| Lab | Lab 03 |
| Chương | Chương 4 — Fine-tune Models and Training Algorithms |
| Practice | Practice 3 — Get started with Hugging Face |
| Bài toán | Phân tích cảm xúc; phân loại văn bản nhị phân |
| Dữ liệu | Bộ dữ liệu văn bản nhị phân do sinh viên chọn (ví dụ: IMDb) |
| Công cụ | Python, transformers, datasets, evaluate |
| Hình thức | Theo quy định của lớp (cá nhân hoặc nhóm) |

## 2. Đề bài gốc

Trích nguyên văn từ slide Chương 4, trang **Practice 3**:

> **Practice 3 - Get started with Hugging Face**
>
> **Exercise 1: Sentiment Analysis with Hugging Face**
> 1. Install the Hugging Face transformers library.
> 2. Use a pre-trained sentiment analysis model from the Hugging Face Hub.
> 3. Tokenize a sample sentence.
> 4. Perform sentiment analysis on the sentence.
>
> **Exercise 2: Finetuning a Pretrained Model for Binary Text Classification**
> In this exercise, you will:
> 1. Install the necessary Hugging Face libraries (transformers, datasets, evaluate).
> 2. Load a simple dataset for binary text classification.
> 3. Load a pretrained model and its tokenizer.
> 4. Preprocess the dataset to be suitable for the model.
> 5. Define training arguments.
> 6. Create a Trainer object and finetune the model.
> 7. Evaluate the finetuned model.
>
> **References:**
> * https://huggingface.co/docs/transformers/en/training#fine-tune-a-pretrained-model
> * https://huggingface.co/blog/sentiment-analysis-python
> * https://www.kaggle.com/code/gauravduttakiit/sentiment-analysis-using-hugging-face
> * https://www.kaggle.com/code/neerajmohan/fine-tuning-bert-for-text-classification

## 3. Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Cài và dùng thư viện `transformers`.
2. Dùng pipeline có sẵn để phân tích cảm xúc một câu.
3. Hiểu tokenizer: mã hóa câu thành token, input ids, attention mask.
4. Nạp bộ dữ liệu văn bản bằng thư viện `datasets`.
5. Tiền xử lý dữ liệu văn bản cho mô hình Transformer.
6. Fine-tune mô hình pretrained bằng `TrainingArguments` và `Trainer`.
7. Đánh giá mô hình bằng thư viện `evaluate`.

## 4. Yêu cầu chi tiết

### 4.1. Exercise 1 — Sentiment Analysis với pipeline

* Cài `transformers`. Ghi rõ phiên bản.
* Chọn một mô hình sentiment analysis pretrained từ Hugging Face Hub. Ghi rõ tên mô hình.
* Viết câu mẫu (tiếng Anh) và tokenize câu đó. In ra kết quả tokenize: số token, token, input ids, attention mask.
* Chạy sentiment analysis trên câu mẫu. In ra nhãn và điểm số.
* Thử thêm vài câu có nội dung cảm xúc khác nhau và ghi lại nhận xét.
* (Tùy chọn) Tự viết lại bước suy luận bằng tokenizer và model thay vì dùng pipeline.

### 4.2. Exercise 2 — Fine-tuning mô hình phân loại văn bản nhị phân

**Dữ liệu**

* Chọn một bộ dữ liệu phân loại văn bản nhị phân. Ví dụ: IMDb.
* Ghi rõ tên bộ dữ liệu, nguồn, số mẫu, số lớp, tỉ lệ chia train/validation/test.
* Kiểm tra dữ liệu: nhãn, độ dài văn bản, mẫu trùng lặp (nếu có).

**Mô hình và tokenizer**

* Chọn một mô hình pretrained phù hợp với văn bản tiếng Anh (ví dụ: DistilBERT, BERT). Ghi rõ tên.
* Nạp tokenizer và mô hình với số lớp đầu ra bằng 2.
* Nêu giới hạn độ dài token tối đa và cách xử lý văn bản dài hơn giới hạn đó.

**Tiền xử lý**

* Tokenize toàn bộ dữ liệu bằng tokenizer, dùng truncation và padding.
* Đổi tên cột nhãn cho phù hợp với mô hình.
* Giữ nguyên tập test để đánh giá cuối cùng.

**Huấn luyện**

* Khai báo `TrainingArguments`: learning rate, batch size, số epoch, evaluation strategy, thư mục lưu output, seed.
* Tạo `Trainer` với mô hình, training arguments, tập train, tập validation, hàm đánh giá (nếu có).
* Ghi lại loss và metric trên validation theo từng epoch.

**Đánh giá**

* Đánh giá mô hình cuối trên tập test bằng accuracy và F1 (dùng `evaluate`).
* (Tùy chọn) Confusion matrix và phân tích một số ví dụ dự đoán sai.
* Thử mô hình đã fine-tune trên vài câu mới.

### 4.3. Thí nghiệm (khuyến khích)

* So sánh ít nhất 2 cấu hình: ví dụ khác learning rate, khác số epoch, hoặc khác mô hình pretrained.
* Lập bảng: cấu hình, siêu tham số, validation accuracy/F1, test accuracy/F1, thời gian huấn luyện.

## 5. Sản phẩm cần nộp

1. Mã nguồn Python hoặc notebook cho Exercise 1 và Exercise 2.
2. Báo cáo: mô hình, dữ liệu, tiền xử lý, siêu tham số, bảng kết quả, nhận xét.
3. Kết quả đánh giá trên tập test và vài ví dụ dự đoán.
4. (Nếu có) Model đã fine-tune hoặc link tới mô hình đã lưu.

## 6. Tiêu chí nghiệm thu

* Exercise 1 chạy được: tokenize câu mẫu và cho ra nhãn cảm xúc kèm điểm số.
* Exercise 2 chạy được từ đầu đến cuối: nạp dữ liệu, tokenize, huấn luyện bằng `Trainer`, đánh giá trên test.
* Báo cáo ghi rõ tên mô hình, tokenizer, bộ dữ liệu, cách chia dữ liệu và mọi siêu tham số.
* Có metric đánh giá trên tập test (accuracy, F1).
* Không dùng tập test trong quá trình chọn mô hình.

## 7. Câu hỏi thảo luận

1. Tokenizer làm gì với một câu văn bản? Vì sao cần attention mask?
2. Pipeline khác tự gọi tokenizer + model ở điểm nào?
3. Vì sao phải truncation và padding khi xử lý văn bản dài?
4. `Trainer` quản lý những việc gì trong vòng huấn luyện?
5. Fine-tuning một mô hình pretrained có lợi gì so với huấn luyện từ đầu khi dữ liệu nhỏ?

## 8. Tài liệu tham khảo

* Hugging Face fine-tuning: https://huggingface.co/docs/transformers/en/training#fine-tune-a-pretrained-model
* Hugging Face sentiment analysis blog: https://huggingface.co/blog/sentiment-analysis-python
* Kaggle sentiment analysis: https://www.kaggle.com/code/gauravduttakiit/sentiment-analysis-using-hugging-face
* Kaggle fine-tuning BERT: https://www.kaggle.com/code/neerajmohan/fine-tuning-bert-for-text-classification
* IMDb dataset: https://huggingface.co/datasets/imdb

## 9. Quan hệ tài liệu

* [README.md](README.md): tóm tắt lab.
* [Presentation Lab 03](../../presentations/presentation_lab_03.md): đề cương trình bày.
* Nguồn đề bài: `Tài liệu DL/Chapter 4 - FINE-TUNE MODELS AND TRAINING ALGORITHMS-3.pdf`, trang Practice 3.
