# techlead-brief

Skill cho AI agent: phân tích và phản biện kỹ thuật theo kiểu techlead. Ngắn, chắc, đọc một lần là quyết được.

Nhiều skill phân tích ngoài kia viết dài và lan man. Đọc càng nhiều càng dễ xao nhãng, tốn thời gian đối chiếu, rồi mất tự tin vào kết luận. Skill này đi ngược lại: chỉ giữ những gì người đọc cần để hiểu đúng và quyết định.

## Dùng khi nào

- Đánh giá đề xuất, thiết kế hay MR của người khác.
- So sánh các phương án.
- Viết báo cáo hoặc tin phản biện gửi khách, BrSE, đồng nghiệp, cấp trên.

## Skill làm gì

1. **Dựng bối cảnh từng phần**: mỗi thành phần ghi vấn đề nó giải, nó làm gì, nguồn ở đâu. Tách bạch hiện trạng, đề xuất của người khác và đề xuất của mình.
2. **Tìm vấn đề thật**: liệt kê mọi đường dẫn tới hậu quả, kiểm xem cách sửa có che hết không.
3. **Minh hoạ bằng kịch bản cụ thể**: có giờ giấc, tên, con số; các mốc thời gian khớp nhau.
4. **Đánh giá từng phương án**: đạt được gì, không đạt được gì, làm ở đâu, giá phải trả, hoàn tác được không.
5. **Tự phản biện**: bỏ những lý lẽ mà đối phương đáp được ngay.
6. **Viết ra** theo thứ tự cố định, kèm checklist trước khi gửi.

Nội dung đầy đủ: [`skills/techlead-brief/SKILL.md`](skills/techlead-brief/SKILL.md).

## Cài đặt

Copy prompt dưới đây, dán vào AI agent bạn đang dùng (Claude Code, Cursor, Codex…). AI sẽ tự cài.

```text
Cài skill "techlead-brief" từ https://github.com/rubykachu/techlead-brief-skill cho tôi.
1. Tải file skills/techlead-brief/SKILL.md từ nhánh main:
   https://raw.githubusercontent.com/rubykachu/techlead-brief-skill/main/skills/techlead-brief/SKILL.md
2. Đặt vào thư mục skill cá nhân của agent đang chạy, giữ nguyên tên thư mục techlead-brief.
   Với Claude Code là ~/.claude/skills/techlead-brief/SKILL.md.
   Agent khác thì dùng thư mục skill (hoặc rules) cá nhân của chính agent đó.
3. Nếu đã có bản cũ thì ghi đè.
4. Đọc lại file đã cài để xác nhận phần đầu có "name: techlead-brief", rồi báo tôi đường dẫn đã cài.
```

Muốn cập nhật lên bản mới thì dán lại đúng prompt này.

## Gỡ cài đặt

```text
Gỡ skill "techlead-brief": xoá thư mục techlead-brief trong thư mục skill cá nhân của agent đang chạy (với Claude Code là ~/.claude/skills/techlead-brief), rồi báo tôi đã xoá đường dẫn nào.
```
