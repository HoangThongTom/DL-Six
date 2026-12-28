# Presentation — Topic VLM: CLIP và đối sánh ảnh – văn bản

## 1. Thông tin

| Nội dung | Mô tả |
| --- | --- |
| Chủ đề | Topic VLM — học biểu diễn và đối sánh ảnh – văn bản |
| Trọng tâm | Học biểu diễn và đối sánh |
| Kiến trúc phân tích chính | Dual Encoder |
| Mô hình đại diện | CLIP |
| Mục tiêu học trọng tâm | Contrastive learning |
| Đầu ra demo | Điểm tương đồng, nhãn, danh sách xếp hạng |
| Đánh giá chính | Accuracy, Recall@K |
| Thời lượng | 15 phút trình bày (gồm demo 4-5 phút), 5 phút hỏi đáp |
| Hình thức | Slide trình bày trước lớp (PDF hoặc PPTX) kèm demo |

## 2. Mục tiêu buổi trình bày

1. Giới thiệu bài toán kết nối thị giác và ngôn ngữ, ứng dụng của biểu diễn đa phương thức.
2. Trình bày kiến trúc Dual Encoder: Image Encoder, Text Encoder, embedding và projection.
3. Giải thích không gian biểu diễn chung: chuẩn hóa vector, cosine similarity, đối sánh ảnh – văn bản.
4. Trình bày Contrastive Learning: positive pairs, negative pairs và ý nghĩa của loss.
5. Phân tích mô hình CLIP: kiến trúc, dữ liệu đầu vào, mục tiêu huấn luyện và cách sử dụng.
6. Trình bày zero-shot classification, image–text retrieval.
7. Trình bày cách đánh giá (Accuracy, Recall@K) và các hạn chế.
8. Chạy demo CLIP tìm kiếm ảnh bằng câu mô tả và báo cáo Recall@1, Recall@5.

## 3. Phân bổ thời gian

| Phần | Nội dung | Thời lượng |
| --- | --- | --- |
| 1 | Giới thiệu bài toán và ứng dụng | 1-2 phút |
| 2 | Dual Encoder và không gian biểu diễn chung | 3 phút |
| 3 | Contrastive Learning | 2 phút |
| 4 | Mô hình CLIP | 2-3 phút |
| 5 | Zero-shot classification và retrieval | 2 phút |
| 6 | Demo CLIP: 30-50 ảnh, 10 truy vấn, Top-5 | 4-5 phút |
| 7 | Đánh giá, hạn chế, phân định phạm vi, kết luận, Q&A | 2 phút |

## 4. Đề cương slide

| Slide | Tiêu đề | Nội dung cần trình bày | Minh họa bắt buộc |
| --- | --- | --- | --- |
| 1 | Trang bìa | Tên chủ đề, tên nhóm, thành viên, ngày trình bày | — |
| 2 | Giới thiệu bài toán | Kết nối thị giác và ngôn ngữ; ứng dụng của biểu diễn đa phương thức; câu hỏi trung tâm: làm sao so sánh ảnh với câu chữ? | Hình minh họa tìm ảnh bằng câu mô tả: câu truy vấn và các ảnh kết quả |
| 3 | Kiến trúc Dual Encoder | Image Encoder và Text Encoder; vai trò của embedding và projection; hai nhánh chạy độc lập | Sơ đồ hai nhánh xử lý: ảnh → Image Encoder → embedding; văn bản → Text Encoder → embedding |
| 4 | Không gian biểu diễn chung | Chuẩn hóa vector về độ dài 1; cosine similarity; vì sao ảnh và văn bản so sánh được với nhau | Ma trận similarity giữa 3 ảnh và 3 mô tả, có số cụ thể và ô đúng/sai được tô màu |
| 5 | Contrastive Learning | Kéo gần cặp ảnh – văn bản phù hợp; đẩy xa các cặp không phù hợp trong batch; ý nghĩa của loss | Sơ đồ batch N cặp ảnh – văn bản: positive pairs nằm trên đường chéo, negative pairs là các ô còn lại; công thức loss mức khái niệm |
| 6 | Mô hình đại diện: CLIP | Kiến trúc (image encoder, text encoder); dữ liệu đầu vào (ảnh, văn bản); mục tiêu huấn luyện; cách sử dụng (tính embedding, so sánh) | Theo dõi một batch qua mô hình: batch ảnh + batch văn bản → hai encoder → ma trận similarity → loss |
| 7 | Zero-shot Classification | Chuyển tên lớp thành mô tả văn bản (prompt); tính similarity ảnh với từng prompt; chọn lớp có similarity cao nhất | Phân loại một ảnh bằng các prompt tên lớp, kèm điểm similarity và nhãn chọn |
| 8 | Image–Text Retrieval | Text-to-image retrieval và image-to-text retrieval; cách xếp hạng | Bảng xếp hạng kết quả tìm kiếm Top-K kèm điểm similarity |
| 9 | Demo CLIP | Thiết lập: 30-50 ảnh, 10 câu truy vấn, mỗi truy vấn có ảnh đúng xác định trước; hiển thị Top-5; báo cáo Recall@1, Recall@5; bổ sung zero-shot classification nếu có | Ảnh chụp màn hình kết quả Top-5 cho vài truy vấn; bảng Recall@1, Recall@5 |
| 10 | Đánh giá và hạn chế | Accuracy, Recall@K là gì và đo thế nào; ảnh hưởng của prompt, dữ liệu huấn luyện và khác biệt miền | Phân tích các kết quả đối sánh sai: ảnh đúng xếp hạng thấp, lý do có thể |
| 11 | Phạm vi chủ đề | Phân định Topic VLM với các hướng khác: trọng tâm, kiến trúc, mô hình, mục tiêu học, đầu ra, đánh giá | Bảng phân định phạm vi |
| 12 | Kết luận và tài liệu tham khảo | Tóm tắt ý chính; danh sách tài liệu tham khảo; Q&A | — |

Ghi chú: slide 9 chỉ điền kết quả thật sau khi chạy demo. Khi chưa có kết quả, ghi rõ cách đo và chỉ số dự kiến.

## 5. Demo bắt buộc

| Yêu cầu | Nội dung |
| --- | --- |
| Dữ liệu | Tập 30-50 ảnh, chọn ảnh đa dạng nội dung |
| Truy vấn | 10 câu truy vấn bằng văn bản |
| Chuẩn đúng | Xác định trước ảnh phù hợp cho mỗi truy vấn (ground truth) |
| Hiển thị | Top-5 ảnh cho mỗi truy vấn kèm điểm similarity |
| Chỉ số | Recall@1, Recall@5 |
| Bổ sung | Zero-shot classification cho một số ảnh (không bắt buộc) |
| Công cụ | Mô hình CLIP pretrained, notebook demo có hướng dẫn chạy |

Ghi chú: mỗi câu truy vấn nên có ít nhất một ảnh đúng. Nếu một truy vấn có nhiều ảnh đúng, ghi rõ trong ground truth trước khi chạy để cách tính Recall@K rõ ràng.

## 6. Phân định phạm vi

| Khía cạnh | Topic VLM |
| --- | --- |
| Trọng tâm | Học biểu diễn và đối sánh |
| Kiến trúc phân tích chính | Dual Encoder |
| Mô hình đại diện | CLIP |
| Mục tiêu học trọng tâm | Contrastive learning |
| Đầu ra demo | Điểm tương đồng, nhãn, danh sách xếp hạng |
| Đánh giá chính | Accuracy, Recall@K |

## 7. Câu hỏi cần chuẩn bị

1. Vì sao embedding ảnh và văn bản có thể so sánh với nhau?
2. Contrastive learning sử dụng các cặp trong batch như thế nào?
3. Zero-shot classification khác phân loại bằng classifier được huấn luyện như thế nào?
4. Vì sao thay đổi cách viết prompt có thể thay đổi kết quả?
5. Vì sao CLIP không trực tiếp sinh đoạn mô tả hoặc hội thoại?

Ghi chú: chuẩn bị câu trả lời dựa trên tài liệu tham khảo ở mục 9 và kết quả demo. Không ghi lời giải sẵn trong slide.

## 8. Sản phẩm nộp

* Slide trình bày dạng PDF hoặc PPTX.
* Notebook demo kèm hướng dẫn chạy.
* Ảnh thử nghiệm, kết quả dự đoán và phân tích lỗi.
* Danh sách tài liệu tham khảo.

## 9. Tài liệu tham khảo

* Radford et al., *Learning Transferable Visual Models From Natural Language Supervision* (CLIP), 2021.
* OpenAI, *CLIP: Connecting Text and Images* (blog giới thiệu CLIP).
* Trang mô hình CLIP trên Hugging Face và tài liệu hướng dẫn sử dụng.
* Tài liệu về contrastive learning và cosine similarity dùng trong môn học.

## 10. Checklist trước buổi trình bày

- [ ] Slide đúng thời lượng, không quá nhiều chữ.
- [ ] Có đủ hình minh họa bắt buộc: hai nhánh xử lý, ma trận similarity 3x3, positive/negative pairs, một batch qua CLIP, prompt phân loại, xếp hạng tìm kiếm, phân tích kết quả sai.
- [ ] Demo chạy được trên tập 30-50 ảnh với 10 câu truy vấn.
- [ ] Ground truth được xác định trước khi chạy demo.
- [ ] Báo cáo Recall@1 và Recall@5 từ kết quả thật.
- [ ] Có bảng phân định phạm vi và câu trả lời cho 5 câu hỏi.
- [ ] Ghi rõ nguồn ảnh và tài liệu tham khảo.
- [ ] Không ghi kết quả chưa có thật.
