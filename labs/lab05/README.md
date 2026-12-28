# Lab 05 — RNN, LSTM, GRU cho dữ liệu chuỗi

Lab cuối của môn. Sinh viên chọn một bài toán dữ liệu chuỗi, biểu diễn chuỗi thành số, rồi xây dựng và so sánh ba kiến trúc SimpleRNN, LSTM, GRU bằng PyTorch.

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
| Lab | Lab 05 |
| Chương | Chương 6 — RNNs |
| Practice | Practice (cuối Chương 6) |
| Bài toán | Xử lý dữ liệu chuỗi bằng RNN, LSTM, GRU |
| Dữ liệu | Tiny Shakespeare (ví dụ), hoặc dữ liệu chuỗi do sinh viên chọn |
| Công cụ | Python, PyTorch |
| Notebook | `rnn_sequence.ipynb` (trống, chưa có mã nguồn) |
| Nguồn đề | `Tài liệu DL/Chapter 6 - RNNs.pdf`, trang Practice |
| Đề bài đầy đủ | [description_lab_05.md](description_lab_05.md) |
| Presentation | [presentation_lab_05.md](presentation_lab_05.md) |

Trang Practice trong slide chỉ có hai liên kết tham khảo (`char-rnn`, `Word-Embedding-PyTorch`) và phần lý thuyết biểu diễn chuỗi. Phần yêu cầu chi tiết đã được diễn giải từ trang Practice và các slide trong Chương 6; xem ghi chú nguồn trong description.

## Mục tiêu học tập

Sau khi hoàn thành lab, sinh viên cần:

1. Phân biệt dữ liệu chuỗi với dữ liệu không có thứ tự.
2. Biểu diễn chuỗi thành số: integer encoding, one-hot encoding, embedding.
3. Xử lý chuỗi có độ dài khác nhau bằng padding và truncation.
4. Xây dựng SimpleRNN, LSTM, GRU bằng PyTorch (`nn.RNN`, `nn.LSTM`, `nn.GRU`).
5. Huấn luyện mô hình cho một bài toán chuỗi và đánh giá kết quả.
6. Giải thích ưu nhược điểm của từng kiến trúc và vai trò của gating.

## Kiến thức nền cần nắm

* Hidden state và cách RNN cập nhật trạng thái qua từng bước thời gian.
* Vấn đề phụ thuộc xa (long-range dependency) và vanishing gradient.
* Cổng của LSTM (input, forget, output) và của GRU (update, reset).
* Bidirectional RNN và encoder-decoder RNN ở mức khái niệm.
* Gradient clipping và cách chọn learning rate.

## Nội dung đề bài

Trang Practice nêu hai nhóm kỹ thuật:

* **Numerical Encoding:** integer encoding, one-hot encoding, embeddings.
* **Handling Variable Lengths:** padding, truncation.

Yêu cầu thực hiện:

1. Chọn một bài toán chuỗi: sinh văn bản theo ký tự (hướng A) hoặc phân loại chuỗi (hướng B).
2. Biểu diễn chuỗi thành số, ghi rõ cách mã hóa.
3. Xây dựng ít nhất 3 mô hình: SimpleRNN, LSTM, GRU.
4. Huấn luyện, đánh giá, so sánh số tham số, thời gian huấn luyện và kết quả.
5. (Tùy chọn) Thực hiện thêm Bidirectional RNN hoặc Encoder-Decoder RNN.

Yêu cầu chi tiết (độ dài chuỗi, cấu hình mô hình, tham số huấn luyện, bảng so sánh) nằm trong [description_lab_05.md](description_lab_05.md).

## Dữ liệu

* Bộ mẫu: Tiny Shakespeare, khoảng 1,1 MB văn bản, 40.000 dòng, dùng cho sinh văn bản theo ký tự.
* Thư mục local: `data/tinyshakespeare/input.txt`.
* Tải từ Google Drive: [lab05-tinyshakespeare](https://drive.google.com/drive/folders/1_ZpLqNT_GBLywKVERfatIqLoquX0in61).
* Nguồn gốc: `https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt`.
* Nếu chọn hướng B, dùng bộ dữ liệu văn bản có nhãn (ví dụ IMDb đã tải ở Lab 03) và ghi rõ nguồn.
* Ghi rõ số mẫu, cách chia train / validation / test, độ dài chuỗi ngắn nhất, dài nhất, trung bình.

## Các bước thực hiện

1. Chọn hướng A hoặc hướng B, ghi rõ lý do chọn.
2. Nạp dữ liệu, thống kê số mẫu, độ dài chuỗi, bộ ký tự hoặc bộ từ vựng.
3. Chọn cách biểu diễn: integer encoding, one-hot hoặc embedding. Ghi rõ kích thước từ vựng, số chiều embedding.
4. Xử lý độ dài khác nhau bằng padding và truncation, ghi rõ giá trị đã dùng.
5. Xây SimpleRNN, LSTM, GRU bằng `nn.Module`. Ghi số lớp, số hidden units, dropout, số tham số.
6. Chọn hàm mất mát, optimizer, learning rate, batch size, số epoch; dùng gradient clipping nếu cần.
7. Huấn luyện từng mô hình, theo dõi loss, lưu checkpoint tốt nhất theo validation.
8. Đánh giá trên test: hướng A dùng loss và đoạn văn sinh ra; hướng B dùng accuracy, F1.
9. Lập bảng so sánh ba mô hình và nhận xét.
10. Vẽ đồ thị loss theo epoch cho train và validation.

## Sản phẩm cần nộp

| Sản phẩm | Nơi đặt |
| --- | --- |
| Notebook hoặc mã nguồn chạy được | `rnn_sequence.ipynb` |
| Báo cáo: dữ liệu, biểu diễn chuỗi, kiến trúc, siêu tham số, bảng so sánh, nhận xét | `report/index.html`, `report/assets/` |
| Đồ thị loss và ví dụ kết quả | `output/` |
| Checkpoint mô hình tốt nhất | `output/` |

## Tiêu chí nghiệm thu

* Mã nguồn chạy được từ đầu đến cuối, không lỗi.
* Có xử lý chuỗi có độ dài khác nhau (padding/truncation) và ghi rõ cách làm.
* Có ít nhất 3 mô hình SimpleRNN, LSTM, GRU được huấn luyện và đánh giá.
* Có bảng so sánh kèm số tham số và kết quả test.
* Báo cáo ghi rõ mọi siêu tham số và cách chia dữ liệu.
* Không dùng tập test trong quá trình chọn mô hình.

## Câu hỏi thảo luận

1. Vì sao thứ tự phần tử quan trọng với dữ liệu chuỗi?
2. Hidden state là gì và được cập nhật như thế nào?
3. Vì sao RNN đơn giản gặp khó khăn với phụ thuộc xa?
4. LSTM có mấy cổng? GRU có mấy cổng? Khác biệt là gì?
5. Vì sao cần padding và truncation khi đưa chuỗi vào mô hình?
6. Embedding khác one-hot encoding ở điểm nào?

## Tài liệu tham khảo

* char-rnn: https://github.com/karpathy/char-rnn
* Word-Embedding-PyTorch: https://github.com/deependujha/Word-Embedding-PyTorch
* PyTorch RNN: https://pytorch.org/docs/stable/generated/torch.nn.RNN.html
* PyTorch LSTM: https://pytorch.org/docs/stable/generated/torch.nn.LSTM.html
* PyTorch GRU: https://pytorch.org/docs/stable/generated/torch.nn.GRU.html
* [Đề bài chi tiết](description_lab_05.md)
* [Presentation](presentation_lab_05.md)

## Cấu trúc thư mục

```text
lab05/
├── README.md
├── description_lab_05.md
├── presentation_lab_05.md
├── rnn_sequence.ipynb
├── data/tinyshakespeare/  # input.txt (không đưa vào Git)
├── report/
│   ├── index.html
│   └── assets/
└── output/                # kết quả thực nghiệm (đưa vào Git)
```

## Trạng thái

Đề bài đã có. Notebook trống. Báo cáo là khung trang. Chưa có kết quả thực nghiệm.
