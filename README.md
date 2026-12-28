# Deep Learning Labs

* **Mô tả:** Repository chứa đề bài thực hành (lab) và đề cương presentation môn Học Sâu (Deep Learning), dựa trên bộ slide trong thư mục `Tài liệu DL`.
* **Phạm vi:** Repo ghi đề bài, presentation và kết quả thực nghiệm (thư mục `output/` của từng lab). Repo không chứa mã nguồn giải và không chứa dữ liệu; dữ liệu lưu trên [Google Drive](https://drive.google.com/drive/folders/1irF6Pcap5cLvpXSF5JY1lhP_LyZG4ySs).

## Nguồn tài liệu

| Chương | File trong `Tài liệu DL` | Nội dung chính |
| --- | --- | --- |
| Chương 1 | `Chapter1. INTRODUCTION TO DEEP LEARNING.pdf` | Khái niệm, lịch sử, ứng dụng, bài toán chính, dataset |
| Chương 2 | `Chapter 2 - ARTIFICIAL NEURAL NETWORKS.pdf` | ANN, MLP, lan truyền xuôi/ngược, hàm mất mát, hàm kích hoạt, quy trình PyTorch |
| Chương 3 | `Chapter 3 - TRAINING DEEP NEURAL NETWORKS (1)-2.pdf` | Vòng huấn luyện PyTorch, validation, TensorBoard, gradient, regularization, transfer learning |
| Chương 4 | `Chapter 4 - FINE-TUNE MODELS AND TRAINING ALGORITHMS-3.pdf` | Fine-tuning, optimizer, learning rate scheduler, gradient clipping, Hugging Face |
| Chương 5 (phần 1) | `Chapter 5 - CNNs_Part1.pdf` | CNN: lớp tích chập, pooling, kiến trúc CNN nổi tiếng |
| Chương 5 (phần 2) | `Chapter 5 - CNNs (part2) - Object_Detection_Survey.pptx.pdf` | Khảo sát object detection, anchor, label assignment |
| Chương 6 | `Chapter 6 - RNNs.pdf` | RNN, LSTM, GRU, bidirectional RNN, encoder-decoder |


## Cấu trúc thư mục

```text
DL-Labs/
├── README.md                 # Giới thiệu repo, nguồn tài liệu, bảng lab
├── docs/
│   └── README.md             # Bảng đối chiếu Chương -> Practice -> Lab
├── labs/
│   ├── README.md             # Quản lý lab, cấu trúc chuẩn của một lab
│   ├── lab01/
│   │   ├── README.md                     # Tóm tắt lab
│   │   ├── description_lab_01.md         # Đề bài chi tiết
│   │   ├── presentation_lab_01.md        # Đề cương presentation
│   │   ├── report/                       # Báo cáo (index.html, assets/)
│   │   ├── output/                       # Kết quả thực nghiệm (đưa vào Git)
│   │   ├── data/                         # Dữ liệu (bỏ qua bởi Git)
│   │   └── fashionmnist_pytorch.ipynb    # Notebook của lab
│   ├── lab02/ ...
│   ├── lab03/ ...
│   ├── lab04/ ...
│   └── lab05/ ...
└── presentations/
    ├── README.md             # Hướng dẫn dùng đề cương presentation
    └── presentation_topic_vlm_clip.md   # Đề cương topic VLM (CLIP)
```

## Danh sách lab

| Lab | Chủ đề | Nguồn trong slide | Đề bài | Presentation |
| --- | --- | --- | --- | --- |
| Lab 01 | Phân loại FashionMNIST với PyTorch | Chương 2 — Practice 1 | [description](labs/lab01/description_lab_01.md) | [presentation](labs/lab01/presentation_lab_01.md) |
| Lab 02 | Transfer learning và fine-tuning mô hình pretrained | Chương 3 — Practice 2 | [description](labs/lab02/description_lab_02.md) | [presentation](labs/lab02/presentation_lab_02.md) |
| Lab 03 | Hugging Face: sentiment analysis và fine-tuning | Chương 4 — Practice 3 | [description](labs/lab03/description_lab_03.md) | [presentation](labs/lab03/presentation_lab_03.md) |
| Lab 04 | CNN cho phân loại ảnh và object detection | Chương 5 — Practice 5 | [description](labs/lab04/description_lab_04.md) | [presentation](labs/lab04/presentation_lab_04.md) |
| Lab 05 | RNN, LSTM, GRU cho dữ liệu chuỗi | Chương 6 — Practice | [description](labs/lab05/description_lab_05.md) | [presentation](labs/lab05/presentation_lab_05.md) |

Chương 1 không có bài Practice trong slide. Chương 1 là kiến thức nền, được dùng làm phần mở đầu trong presentation của các lab.

## Trạng thái

Tất cả lab đang ở trạng thái **đề bài**. Chưa có triển khai, chưa có kết quả.
