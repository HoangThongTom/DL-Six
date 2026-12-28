# Quản lý bài lab

Thư mục này chứa đề bài của các bài thực hành môn Học Sâu. Repo chỉ ghi đề bài, không chứa mã nguồn và không chứa lời giải.

## Cấu trúc chuẩn của một lab

```text
labs/
└── lab0X/
    ├── README.md               # Tóm tắt lab: mục tiêu, nội dung, sản phẩm cần nộp
    └── description_lab_0X.md   # Đề bài chi tiết: đề gốc, yêu cầu, sản phẩm, tiêu chí nghiệm thu
```

## Cấu trúc của một file `description_lab_0X.md`

1. **Thông tin chung:** lab số mấy, chương nào, Practice nào, chủ đề.
2. **Đề bài gốc:** nội dung Practice chép nguyên văn từ slide.
3. **Mục tiêu học tập:** sinh viên cần nắm được gì sau bài lab.
4. **Yêu cầu chi tiết:** dữ liệu, tiền xử lý, mô hình, huấn luyện, đánh giá, trực quan hóa.
5. **Sản phẩm cần nộp:** danh sách file và nội dung báo cáo.
6. **Tiêu chí nghiệm thu:** điều kiện để bài lab được đánh giá là đạt.
7. **Câu hỏi thảo luận:** câu hỏi dùng cho báo cáo và buổi trình bày.
8. **Tài liệu tham khảo:** link có trong slide hoặc tài liệu chính thức.
9. **Quan hệ tài liệu:** liên kết tới README và presentation của lab.

## Danh sách lab

* **Lab 01:** [Phân loại FashionMNIST với PyTorch](lab01/description_lab_01.md) — Chương 2, Practice 1.
* **Lab 02:** [Transfer learning và fine-tuning mô hình pretrained](lab02/description_lab_02.md) — Chương 3, Practice 2.
* **Lab 03:** [Hugging Face: sentiment analysis và fine-tuning](lab03/description_lab_03.md) — Chương 4, Practice 3.
* **Lab 04:** [CNN cho phân loại ảnh và object detection](lab04/description_lab_04.md) — Chương 5, Practice 5.
* **Lab 05:** [RNN, LSTM, GRU cho dữ liệu chuỗi](lab05/description_lab_05.md) — Chương 6, Practice.

## Nguyên tắc của repo

* Chỉ ghi đề bài. Không viết mã nguồn, không viết lời giải, không ghi kết quả.
* Không thêm dữ liệu, checkpoint hoặc output vào Git.
* Đề bài gốc từ slide luôn được giữ nguyên văn và ghi rõ nguồn.
* Nếu đề trong slide không đầy đủ, ghi rõ phần nào là diễn giải.
