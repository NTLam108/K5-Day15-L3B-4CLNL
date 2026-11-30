# Reflection — Nguyễn Đức Hiếu

1. **Vai trò + phần mình làm:**
   Mình phụ trách dữ liệu chính sách Shopee và phần kỹ thuật của bản chạy thử. Nhóm viết lại chính sách thành 35 đoạn có mã trong `data/shopee_policy.md`, mô tả nguồn và giới hạn ở `data/DATA_CARD.md`; công cụ `tra_dieu_khoan` trong `codebase/tools.py` tra các đoạn này cho workflow trong `codebase/agent.py`.
   Ở CP3, mình cùng Codex nối Groq trong `codebase/ai.py`, chạy lượt 1 (`eval/run-1.csv`, commit `5650974`) và đối chiếu chính sách với nguồn. Trước lượt 2, mình cùng Codex sửa phần nhận diện thông tin, kiểm tra kết luận in đậm và chạy lại bộ 24 câu (`eval/run-2.csv`, commit `7029863`).

2. **AI hỗ trợ mình thế nào:**
   Nhóm dùng Claude Code hỗ trợ bản đầu workflow, công cụ tra cứu và viết lại các điều khoản; mình dùng Codex để hỗ trợ nối API, chạy đánh giá và sửa các lỗi trong code. Phần sử dụng AI được ghi trong `docs/ai-usage.md`.
   Output AI vẫn cần đối chiếu: lần thử đầu, model dùng dấu gạch Unicode trong mã điều khoản khiến bước kiểm căn cứ không nhận ra mã; Codex đã chuẩn hóa dấu gạch trước khi kiểm tra. Nhóm cũng đối chiếu lại SP-22 và SP-31 với nguồn Shopee, làm rõ ngoại lệ về thời hạn phản hồi và quyền quyết định hoàn tiền.
   Mình thấy cần đọc hiểu luồng, kiểm tra trace và kết quả thực tế, không chỉ dựa vào lời giải thích của AI hoặc việc chương trình chạy hết.

3. **Một câu thử trượt và bài học:**
   Ở `B23`, người bán đề nghị hoàn tiền một phần hoặc chuyển trao đổi sang Zalo. Lượt 2 đã đưa `SP-35` vào ngữ cảnh, nhưng model vẫn bỏ sót cảnh báo về việc liên lạc ngoài hệ thống Shopee; câu này vẫn trượt theo `eval/report.md`.
   Bài học mình rút ra là tra được điều khoản và trích mã có thật chưa đủ: cần kiểm xem câu trả lời đã giải thích đúng nội dung và trả lời đủ các rủi ro trong tình huống chưa. Bước kiểm hiện tại chỉ xác nhận mã tồn tại, nên vẫn cần người mua đối chiếu nguồn và tự quyết định trước khi gửi yêu cầu.
