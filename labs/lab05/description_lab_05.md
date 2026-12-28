# Description — Lab 05: RNN, LSTM, GRU cho dữ liệu chuỗi

## 1. Thông tin chung

| Nội dung | Mô tả |
| --- | --- |
| Lab | Lab 05 |
| Chương | Chương 6 — RNNs |
| Practice | Practice (cuối Chương 6) |
| Bài toán | Xử lý dữ liệu chuỗi bằng RNN, LSTM, GRU |
| Dữ liệu | Dữ liệu chuỗi do sinh viên chọn |
| Công cụ | Python, PyTorch |
| Hình thức | Theo quy định của lớp (cá nhân hoặc nhóm) |

## 2. Đề bài gốc và ghi chú nguồn

Trong slide Chương 6, trang **Practice** ghi:

> **Practice**
>
> * https://github.com/karpathy/char-rnn
> * https://github.com/deependujha/Word-Embedding-PyTorch
>
> **Sequence representation for RNNs** involves converting your sequential data into a numerical format that the model can understand. Key techniques include:
>
> **Numerical Encoding:**
> * Integer Encoding: Assigning unique integers to distinct items (e.g., words, categories).
> * One-Hot Encoding: Creating binary vectors for each item, indicating its presence.
> * Embeddings: Learning dense, low-dimensional vector representations capturing semantic relationships (especially for high-cardinality categorical data like words).
>
> **Handling Variable Lengths:**
> * Padding: Adding special tokens to shorter sequences to match the length of the longest.
> * Truncation: Shortening longer sequences to a fixed maximum length.

Các slide trước đó trình bày: dữ liệu chuỗi, cấu trúc và hoạt động của RNN, hidden state, các kiến trúc RNN (Simple RNN, LSTM, GRU, Bidirectional RNN, Encoder-Decoder RNN), ưu nhược điểm của từng kiến trúc, và ví dụ LSTM trong PyTorch.

**Ghi chú:** Slide Practice chỉ có hai liên kết tham khảo. Nội dung dưới đây được diễn giải từ trang Practice và các slide trong Chương 6. Giảng viên có thể điều chỉnh phạm vi.

## 3. Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Phân biệt dữ liệu chuỗi với dữ liệu không có thứ tự.
2. Biểu diễn chuỗi thành số: integer encoding, one-hot encoding, embedding.
3. Xử lý chuỗi có độ dài khác nhau bằng padding và truncation.
4. Xây dựng SimpleRNN, LSTM, GRU bằng PyTorch (`nn.RNN`, `nn.LSTM`, `nn.GRU`).
5. Huấn luyện mô hình cho một bài toán chuỗi và đánh giá kết quả.
6. Giải thích ưu nhược điểm của RNN, LSTM, GRU và vai trò của gating.

## 4. Yêu cầu chi tiết

### 4.1. Dữ liệu chuỗi

Sinh viên chọn một trong hai hướng sau (hoặc hướng khác nếu được giảng viên đồng ý):

* **Hướng A — Sinh văn bản theo ký tự:** dùng một văn bản làm dữ liệu, huấn luyện mô hình dự đoán ký tự tiếp theo.
* **Hướng B — Phân loại chuỗi:** dùng dữ liệu văn bản có nhãn (ví dụ: phân loại cảm xúc), huấn luyện mô hình phân loại cả chuỗi.

Ghi rõ:

* Tên và nguồn dữ liệu.
* Số mẫu, cách chia train/validation/test.
* Độ dài chuỗi: ngắn nhất, dài nhất, trung bình.
* Cách xử lý chuỗi có độ dài khác nhau (padding, truncation) và giá trị cụ thể.

### 4.2. Biểu diễn chuỗi

* Trình bày cách mã hóa chuỗi đã dùng: integer encoding, one-hot encoding hoặc embedding.
* Nếu dùng embedding, ghi rõ kích thước từ vựng và số chiều embedding.
* Với hướng B, nêu cách đưa đầu ra của mô hình (hidden state cuối, hoặc các hidden state) vào lớp phân loại.

### 4.3. Mô hình

* Xây dựng ít nhất 3 mô hình: SimpleRNN, LSTM, GRU, bằng `nn.Module`.
* Ghi rõ: số lớp RNN, số hidden units, kích thước embedding, dropout (nếu có), số lớp đầu ra.
* Ghi rõ tổng số tham số của từng mô hình.
* (Tùy chọn) Thực hiện thêm Bidirectional RNN hoặc Encoder-Decoder RNN.

### 4.4. Huấn luyện

* Chọn hàm mất mát phù hợp (ví dụ: CrossEntropyLoss cho phân loại ký tự hoặc phân loại văn bản).
* Chọn optimizer, learning rate, batch size, số epoch.
* Dùng gradient clipping nếu cần (theo Chương 4) và ghi rõ giá trị đã dùng.
* Theo dõi loss và accuracy (nếu có) trên train và validation theo từng epoch.
* Lưu checkpoint tốt nhất theo validation.

### 4.5. Đánh giá và so sánh

* Báo cáo kết quả đánh giá trên tập test:
  * Hướng A: loss; một số đoạn văn bản do mô hình sinh ra.
  * Hướng B: accuracy, F1 (và confusion matrix nếu có).
* Lập bảng so sánh SimpleRNN, LSTM, GRU: số tham số, thời gian huấn luyện, kết quả trên validation và test.
* Nhận xét: kiến trúc nào tốt hơn trên dữ liệu này? Vì sao?

### 4.6. Trực quan hóa

* Đồ thị loss theo epoch cho train và validation của từng mô hình.
* (Tùy chọn) So sánh loss của 3 mô hình trên cùng một đồ thị.

## 5. Sản phẩm cần nộp

1. Mã nguồn Python hoặc notebook chạy được từ đầu đến cuối.
2. Báo cáo: dữ liệu, cách biểu diễn chuỗi, kiến trúc, siêu tham số, bảng so sánh, nhận xét.
3. Biểu đồ loss và một số ví dụ kết quả.
4. Checkpoint mô hình tốt nhất.

## 6. Tiêu chí nghiệm thu

* Mã nguồn chạy được từ đầu đến cuối, không lỗi.
* Có xử lý chuỗi có độ dài khác nhau (padding/truncation) và ghi rõ cách làm.
* Có ít nhất 3 mô hình SimpleRNN, LSTM, GRU được huấn luyện và đánh giá.
* Có bảng so sánh kèm số tham số và kết quả test.
* Báo cáo ghi rõ mọi siêu tham số và cách chia dữ liệu.
* Không dùng tập test trong quá trình chọn mô hình.

## 7. Câu hỏi thảo luận

1. Vì sao thứ tự phần tử quan trọng với dữ liệu chuỗi?
2. Hidden state là gì và được cập nhật như thế nào?
3. Vì sao RNN đơn giản gặp khó khăn với phụ thuộc xa (long-range dependencies)?
4. LSTM có mấy cổng? GRU có mấy cổng? Khác biệt là gì?
5. Vì sao cần padding và truncation khi đưa chuỗi vào mô hình?
6. Embedding khác one-hot encoding ở điểm nào?

## 8. Tài liệu tham khảo

* char-rnn: https://github.com/karpathy/char-rnn
* Word-Embedding-PyTorch: https://github.com/deependujha/Word-Embedding-PyTorch
* PyTorch RNN: https://pytorch.org/docs/stable/generated/torch.nn.RNN.html
* PyTorch LSTM: https://pytorch.org/docs/stable/generated/torch.nn.LSTM.html
* PyTorch GRU: https://pytorch.org/docs/stable/generated/torch.nn.GRU.html

## 9. Quan hệ tài liệu

* [README.md](README.md): tóm tắt lab.
* [Presentation Lab 05](../../presentations/presentation_lab_05.md): đề cương trình bày.
* Nguồn đề bài: `Tài liệu DL/Chapter 6 - RNNs.pdf`, trang Practice.
