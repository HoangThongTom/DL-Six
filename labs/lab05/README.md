# Lab 05 — RNN, LSTM, GRU cho dữ liệu chuỗi

| Nội dung | Mô tả |
| --- | --- |
| Chương | Chương 6 — RNNs |
| Practice | Practice (cuối Chương 6) |
| Dữ liệu | Dữ liệu chuỗi do sinh viên chọn (ví dụ: văn bản, chuỗi ký tự) |
| Công cụ | Python, PyTorch |
| Trạng thái | Đề bài |

## Mục tiêu

Hiểu dữ liệu chuỗi và cách biểu diễn chuỗi cho RNN. Xây dựng SimpleRNN, LSTM, GRU bằng PyTorch. So sánh các kiến trúc trên bài toán dữ liệu chuỗi.

## Nội dung đề bài

* Biểu diễn chuỗi: integer encoding, one-hot encoding, embedding; padding và truncation cho chuỗi có độ dài khác nhau.
* Xây dựng và huấn luyện mô hình RNN/LSTM/GRU cho một bài toán chuỗi (ví dụ: sinh văn bản theo ký tự, hoặc phân loại văn bản).
* Huấn luyện, đánh giá và so sánh các kiến trúc.
* (Tùy chọn) Tìm hiểu encoder-decoder RNN.

## Sản phẩm cần nộp

* Mã nguồn hoặc notebook chạy được.
* Báo cáo: cách biểu diễn chuỗi, kiến trúc, siêu tham số, bảng so sánh, nhận xét.
* Biểu đồ loss và một số ví dụ kết quả (văn bản sinh ra hoặc dự đoán).

## Tài liệu

* [Đề bài chi tiết](description_lab_05.md)
* [Presentation](../../presentations/presentation_lab_05.md)
* char-rnn: https://github.com/karpathy/char-rnn
* Word-Embedding-PyTorch: https://github.com/deependujha/Word-Embedding-PyTorch

## File code

* `rnn_sequence.ipynb`: notebook cua lab. Hien chi co ghi chu, chua co ma nguon.
