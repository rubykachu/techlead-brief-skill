---
name: techlead-brief-skill
description: Phân tích một vấn đề hoặc một đề xuất kỹ thuật theo cách của techlead, rồi giải thích hoặc phản biện cho người khác hiểu (khách, BrSE, đồng nghiệp, cấp trên). Dùng khi cần đánh giá đề xuất/thiết kế/MR của người khác, so sánh phương án, viết báo cáo hay tin phản biện để người đọc quyết định được, hoặc khi được hỏi "giải thích giúp", "phản biện đề xuất này", "viết báo cáo gửi khách/BrSE", "phương án nào hợp lý hơn". Use for analysing a technical problem or someone else's proposal and explaining or rebutting it clearly.
---

# Phân tích và giải thích vấn đề kỹ thuật như một techlead

Mục tiêu: người đọc hiểu đúng bối cảnh, thấy vấn đề thật, và đủ thông tin để quyết định. Lý lẽ phải đứng vững khi bị hỏi vặn, vì báo cáo mang tên người gửi.

Làm theo thứ tự dưới đây. Không nhảy sang nhận định giải pháp khi bối cảnh chưa rõ.

## 1. Dựng bối cảnh, từng phần một

Với mỗi thành phần liên quan (một task, một MR, một module, một đề xuất):

- **Vấn đề nó giải là gì**, theo lời của chính nó (lấy từ tài liệu, mô tả MR, ticket).
- **Nó làm gì để giải**, ở mức đủ hiểu, không đi vào chi tiết code.
- **Nguồn**: đọc ở đâu, bản nào, ngày nào. Nguồn có thể cũ thì nói ra.

Tách bạch ba thứ, không để lẫn:

| Loại | Ví dụ cách ghi |
|---|---|
| Hiện trạng / việc đang làm | "MR X ghi rằng…" |
| Đề xuất của người khác | "Anh A đề xuất…" |
| Đề xuất của mình | "Bên mình đề xuất…" |

Tự kiểm: người đọc có biết câu nào là sự thật, câu nào là ý kiến, và ý kiến của ai không?

## 2. Tìm vấn đề thật

Đừng dừng ở triệu chứng hay ở cách người khác gọi tên vấn đề. Hỏi: **cái gì thật sự gây ra hậu quả?**

- Liệt kê mọi đường dẫn tới hậu quả đó, không chỉ đường đang được bàn.
- Kiểm xem một cách sửa có che hết các đường đó không, hay chỉ một đường.

Tự kiểm: nếu sửa đúng chỗ mình chỉ ra, các đường khác dẫn tới cùng hậu quả có được che theo không?

Minh hoạ ngắn: worker bị tắt khi hệ thống tự giảm máy thì job đang chạy bị cắt. Vấn đề thật không phải "thiếu một bước dừng nhận việc", mà là "thời gian chờ trước khi tắt quá ngắn". Thời gian đó áp cho mọi kiểu tắt máy, không riêng lúc giảm máy.

## 3. Minh hoạ bằng kịch bản cụ thể

Chỗ nào trừu tượng thì dựng một kịch bản có giờ giấc, tên thực thể (máy A, B, C; job Y) và con số (job chạy 3 phút).

- Các mốc thời gian phải khớp nhau. Đọc lại và tự hỏi "con số này từ đâu ra?" ở từng dòng.
- Có độ trễ, race condition hay thứ tự sự kiện quan trọng thì nói thẳng ra.
- Tên trong ví dụ không được trùng tên phương án hay thuật ngữ khác (máy B và phương án B là một lỗi hay gặp).

## 4. Đánh giá từng phương án

Với mỗi phương án, kể cả phương án của mình, trả lời đủ:

| Câu hỏi | Ý nghĩa |
|---|---|
| Đạt được gì | Hậu quả nào được chặn, trong trường hợp nào |
| Không đạt được gì | Trường hợp nào vẫn còn lọt |
| Làm ở đâu | Cấu hình hạ tầng, code, quy trình vận hành, hay thói quen người dùng |
| Giá phải trả | Công làm, thành phần mới phải vận hành, chỗ mới có thể hỏng, chi phí |
| Hoàn tác được không | Bỏ đi có dễ không |

Nguyên tắc chọn:

- Ưu tiên cách **đơn giản và phổ biến** mà nhiều hệ thống thực tế đang dùng. Cơ chế tự chế cồng kềnh phải có lý do rất rõ.
- Bám đúng **phạm vi** của việc. Việc hạ tầng thì không kéo sang sửa logic nghiệp vụ, chỉ nêu nếu thật cần.
- Luôn xét cả phương án **đổi cách dùng hay quy trình** như một lựa chọn ngang hàng.
- Thiếu số liệu để quyết thì nói ra, và đặt việc xin số liệu thành một mục riêng.

## 5. Tự phản biện trước khi gửi

Với từng lý lẽ, đóng vai người bị phản biện:

- **Họ trả lời được ngay không?** Ví dụ "thiết kế đã có nhánh xử lý lỗi rồi". Nếu được thì lý lẽ đó yếu: viết lại cho đúng trường hợp còn lọt, hoặc bỏ.
- **Lý lẽ này có áp dụng được cho cả phương án kia không?** Một cải tiến cả hai bên đều thêm được thì không phải điểm khác biệt. Viết lại thành "phần này cách nào cũng nên làm, phần còn lại thì…".
- **Có nói quá không?** Ví dụ "không job nào kịp chạy xong" trong khi phần lớn job chạy vài giây.

Một lý lẽ yếu làm mất uy tín của cả bài. Ít lý lẽ mà chắc thì tốt hơn nhiều lý lẽ mà lung lay.

## 6. Viết ra

Thứ tự:

1. **Bối cảnh**: từng phần, như mục 1.
2. **Ví dụ** cho vấn đề, như mục 3.
3. **Đề xuất của người kia**: tóm trung thực, không bóp méo.
4. **Lý do chưa nên** (nếu phản biện): chỉ giữ lý lẽ đã qua mục 5.
5. **Đề xuất của mình**: kèm đạt được gì, không đạt được gì, làm ở đâu.
6. **Cần gì từ người đọc**: số liệu, quyết định, ai làm ticket nào.
7. **Tài liệu tham khảo**: link chính thức. Phải tự mở từng link và thấy đúng câu mình dẫn; không mở được thì bỏ hoặc ghi rõ là chưa kiểm.

Cách viết:

- Mộc mạc, câu ngắn, đọc một lần là hiểu. Không viết dài để tỏ ra kỹ.
- Dùng từ chính xác về hệ quả. Ví dụ "job bị ngắt, trả về hàng đợi và chạy lại từ đầu" khác hẳn "job bị dừng" hay "job bị mất".
- Thuật ngữ chuyên môn dùng lần đầu thì giải thích kèm một vế ngắn.
- Không dẫn số liệu chưa ai kiểm (ước lượng công, chi phí) như sự thật. Ghi là ước lượng, hoặc bỏ.

## Checklist trước khi gửi

- [ ] Mỗi thành phần trong bối cảnh có đủ "vấn đề, cách làm, nguồn".
- [ ] Phân biệt rõ hiện trạng, đề xuất của người khác, đề xuất của mình.
- [ ] Vấn đề thật được gọi tên, và đã kiểm mọi đường dẫn tới hậu quả.
- [ ] Ví dụ có mốc thời gian khớp nhau, không trùng tên.
- [ ] Mỗi phương án có đủ đạt được, không đạt được, làm ở đâu, giá phải trả.
- [ ] Mọi lý lẽ phản biện đã qua mục 5.
- [ ] Có mục xin số liệu hay quyết định nếu còn thiếu.
- [ ] Đã mở từng link tham khảo.
- [ ] Đánh số mục liền mạch, không lỗi chính tả.
