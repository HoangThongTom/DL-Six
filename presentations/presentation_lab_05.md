# Presentation — Lab 05: RNN, LSTM, GRU cho dữ liệu chuỗi

## 1. Thông tin

| Nội dung | Mô tả |
| --- | --- |
| Chương nền | Chương 6 — RNNs |
| Đề bài | [description_lab_05.md](../labs/lab05/description_lab_05.md) |
| Thời lượng | 10-15 phút trình bày, 5 phút hỏi đáp |
| Hình thức | Slide trình bày trước lớp |

## 2. Mục tiêu buổi trình bày

1. Giới thiệu dữ liệu chuỗi và các bài toán trên dữ liệu chuỗi.
2. Tóm tắt kiến thức nền: RNN, hidden state, LSTM, GRU, bidirectional RNN, encoder-decoder.
3. Trình bày cách biểu diễn chuỗi và kế hoạch thực hiện lab.

## 3. Phân bổ thời gian

| Phần | Nội dung | Thời lượng |
| --- | --- | --- |
| 1 | Giới thiệu và đặt vấn đề | 1-2 phút |
| 2 | Kiến thức nền: RNN và hidden state | 3 phút |
| 3 | Kiến thức nền: LSTM, GRU, bidirectional, encoder-decoder | 3 phút |
| 4 | Biểu diễn chuỗi và đề bài | 3 phút |
| 5 | Kế hoạch thí nghiệm và đánh giá | 2 phút |
| 6 | Kết luận, tài liệu, Q&A | 2 phút |

## 4. Đề cương slide

| Slide | Tiêu đề | Nội dung cần trình bày | Nguồn |
| --- | --- | --- | --- |
| 1 | Trang bìa | Tên lab, tên nhóm, thành viên, ngày trình bày | — |
| 2 | Dữ liệu chuỗi | Định nghĩa; các loại dữ liệu chuỗi (sinh học, chuỗi thời gian, văn bản, khác); đặc điểm: thứ tự, phụ thuộc, độ dài thay đổi | Chương 6 |
| 3 | RNN là gì | Mạng hồi tiếp; hidden state; xử lý chuỗi từng phần tử; vòng lặp thông tin theo thời gian | Chương 6 |
| 4 | Các dạng bài toán RNN | Một-nhiều, nhiều-một, nhiều-nhiều; ví dụ cho từng dạng | Chương 6 |
| 5 | Hạn chế của RNN đơn giản | Vanishing/exploding gradient; khó học phụ thuộc xa | Chương 6 |
| 6 | LSTM | Cấu trúc; các cổng: input, forget, output; cell state và hidden state | Chương 6 |
| 7 | GRU | Cấu trúc; hai cổng: update, reset; so sánh với LSTM | Chương 6 |
| 8 | Bidirectional RNN và Encoder-Decoder | Đọc chuỗi hai chiều; encoder nén chuỗi thành context vector; decoder sinh chuỗi | Chương 6 |
| 9 | Biểu diễn chuỗi | Integer encoding, one-hot encoding, embedding; padding và truncation | Chương 6, trang Practice |
| 10 | Đề bài lab | Hướng A: sinh văn bản theo ký tự; Hướng B: phân loại chuỗi; yêu cầu so sánh SimpleRNN, LSTM, GRU | Trang Practice, đề bài lab 05 |
| 11 | Quy trình dự kiến | Chuẩn bị dữ liệu -> biểu diễn chuỗi -> xây mô hình -> huấn luyện -> đánh giá -> so sánh | Đề bài lab 05 |
| 12 | Kế hoạch thí nghiệm và đánh giá | Dữ liệu sẽ dùng; siêu tham số dự kiến; chỉ số đánh giá (loss, accuracy, F1); phân công | Đề bài lab 05 |
| 13 | Kết luận và tài liệu | Tóm tắt; tài liệu tham khảo; lời cảm ơn; Q&A | — |

## 5. Ghi chú trình bày

* Slide 3-8 trình bày lý thuyết Chương 6; dùng hình minh họa cell LSTM và GRU.
* Slide 10-12 nêu yêu cầu và kế hoạch, không ghi kết quả nếu lab chưa chạy.
* Khi lab đã có kết quả, thêm slide kết quả thật (bảng so sánh RNN/LSTM/GRU, đồ thị loss, ví dụ sinh văn bản) trước slide kết luận.

## 6. Câu hỏi dự kiến

1. Vì sao RNN cần hidden state?
2. Vì sao RNN đơn giản khó học phụ thuộc xa?
3. LSTM có mấy cổng? GRU có mấy cổng? Khác biệt chính là gì?
4. Vì sao cần padding và truncation?
5. Embedding khác one-hot encoding thế nào?
6. Encoder-Decoder dùng cho bài toán nào?

Ghi chú: chuẩn bị câu trả lời dựa trên Chương 6.

## 7. Checklist trước buổi trình bày

- [ ] Slide đúng thời lượng, không quá nhiều chữ.
- [ ] Có hình minh họa RNN, cell LSTM, cell GRU, encoder-decoder.
- [ ] Ghi rõ hướng bài toán, dữ liệu và siêu tham số dự kiến.
- [ ] Ghi rõ nguồn ảnh và tài liệu tham khảo.
- [ ] Không ghi kết quả chưa có thật.
