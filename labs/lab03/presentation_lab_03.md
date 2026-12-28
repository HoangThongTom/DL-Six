# Presentation — Lab 03: Hugging Face: sentiment analysis và fine-tuning

## 1. Thông tin

| Nội dung | Mô tả |
| --- | --- |
| Chương nền | Chương 4 — Fine-tune Models and Training Algorithms |
| Đề bài | [description_lab_03.md](../labs/lab03/description_lab_03.md) |
| Thời lượng | 10-15 phút trình bày, 5 phút hỏi đáp |
| Hình thức | Slide trình bày trước lớp |

## 2. Mục tiêu buổi trình bày

1. Giới thiệu bài toán phân tích cảm xúc và phân loại văn bản nhị phân.
2. Tóm tắt kiến thức nền: fine-tuning, optimizer, learning rate scheduler, gradient clipping.
3. Trình bày hai exercise của Practice 3 và kế hoạch thực hiện.

## 3. Phân bổ thời gian

| Phần | Nội dung | Thời lượng |
| --- | --- | --- |
| 1 | Giới thiệu và đặt vấn đề | 1-2 phút |
| 2 | Kiến thức nền Chương 4 | 3 phút |
| 3 | Exercise 1: sentiment analysis với pipeline | 2 phút |
| 4 | Exercise 2: fine-tuning mô hình phân loại văn bản | 4 phút |
| 5 | Kế hoạch thí nghiệm và đánh giá | 2 phút |
| 6 | Kết luận, tài liệu, Q&A | 2 phút |

## 4. Đề cương slide

| Slide | Tiêu đề | Nội dung cần trình bày | Nguồn |
| --- | --- | --- | --- |
| 1 | Trang bìa | Tên lab, tên nhóm, thành viên, ngày trình bày | — |
| 2 | Đặt vấn đề | Phân tích cảm xúc là gì; vì sao dùng mô hình pretrained cho văn bản | Chương 4 |
| 3 | Mục tiêu lab | Tóm tắt Practice 3: Exercise 1 và Exercise 2 | Chương 4, Practice 3 |
| 4 | Fine-tuning là gì | Định nghĩa; lợi ích; các bước fine-tuning; khi nào nên fine-tuning | Chương 4 |
| 5 | Optimizer | SGD, Adam, RMSprop, Adagrad, AdamW; cách chọn; learning rate, batch size, số epoch | Chương 4 |
| 6 | Kỹ thuật huấn luyện | Learning rate scheduling; regularization; BatchNorm; early stopping; data augmentation | Chương 4 |
| 7 | Gradient clipping và debug | Vai trò gradient clipping; theo dõi loss, gradient; công cụ debug và logging | Chương 4 |
| 8 | Hugging Face là gì | transformers, datasets, evaluate; model hub; pipeline | Chương 4, Practice 3 |
| 9 | Exercise 1 | Cài transformers; chọn mô hình; tokenize câu mẫu; chạy sentiment analysis | Practice 3 |
| 10 | Tokenizer | Token, input ids, attention mask; truncation và padding; độ dài tối đa | Chương 4, Practice 3 |
| 11 | Exercise 2 — quy trình | Cài thư viện; nạp dữ liệu; nạp mô hình và tokenizer; tiền xử lý; TrainingArguments; Trainer; đánh giá | Practice 3 |
| 12 | Dữ liệu và mô hình dự kiến | Bộ dữ liệu sẽ dùng; mô hình pretrained sẽ dùng; cách chia dữ liệu | Đề bài lab 03 |
| 13 | Kế hoạch đánh giá | Accuracy, F1; đánh giá trên test; các cấu hình sẽ so sánh | Đề bài lab 03 |
| 14 | Phân công và tiến độ | Việc của từng thành viên; mốc thời gian; rủi ro (tài nguyên tính toán) | — |
| 15 | Kết luận và tài liệu | Tóm tắt; tài liệu tham khảo; lời cảm ơn; Q&A | — |

## 5. Ghi chú trình bày

* Slide 4-7 trình bày lý thuyết Chương 4; không sao chép mã nguồn lên slide.
* Slide 12-13 nêu kế hoạch, không ghi kết quả nếu lab chưa chạy.
* Khi lab đã có kết quả, thêm slide kết quả thật (bảng metric, ví dụ dự đoán) trước slide phân công.

## 6. Câu hỏi dự kiến

1. Fine-tuning khác huấn luyện từ đầu ở điểm nào?
2. Vì sao AdamW thường được dùng cho mô hình ngôn ngữ?
3. Tokenizer và attention mask dùng để làm gì?
4. Vì sao cần truncation khi văn bản dài hơn giới hạn của mô hình?
5. Trainer quản lý những bước nào trong vòng huấn luyện?

Ghi chú: chuẩn bị câu trả lời dựa trên Chương 4 và tài liệu Hugging Face.

## 7. Checklist trước buổi trình bày

- [ ] Slide đúng thời lượng, không quá nhiều chữ.
- [ ] Có sơ đồ quy trình fine-tuning và quy trình của Trainer.
- [ ] Ghi rõ tên mô hình, tokenizer và bộ dữ liệu dự kiến.
- [ ] Ghi rõ nguồn ảnh và tài liệu tham khảo.
- [ ] Không ghi kết quả chưa có thật.
