---
name: calibrate-followup-prompt
description: Hiệu chuẩn prompt tiếp nối khi người dùng muốn viết lại một yêu cầu sửa, nối tiếp hoặc bàn giao việc đang làm. Dùng khi prompt phụ thuộc vào kết quả trước hoặc có phản hồi thay đổi phạm vi.
---

# Hiệu chuẩn prompt tiếp nối

Biến một phản hồi ngắn thành yêu cầu tiếp nối đủ rõ cho người nhận. Giữ mục tiêu chung và chỉ làm rõ phần thay đổi ở lượt hiện tại.

## Xác định thay đổi

- Tìm đối tượng mà các cụm như “cái này”, “vẫn vậy”, “như bản cũ” hoặc “chỗ đó” đang chỉ tới. Ưu tiên thông tin từ yêu cầu mới nhất, đầu ra đang được nói đến và các quyết định đã chốt. Nếu có nhiều đối tượng khả dĩ và chọn nhầm sẽ đổi kết quả, hỏi đúng một câu để xác định đối tượng.
- Mở prompt bằng trạng thái hiện tại có thể kiểm tra và hành động mới cần làm. Mang theo những ràng buộc còn tác dụng đến bước này, chẳng hạn logic đã chốt, người đọc, ngôn ngữ hoặc model dữ liệu. Nếu bản mới thay đổi ngôn ngữ, định dạng hay mức chi tiết, áp dụng thay đổi đúng cho đầu ra đang nói tới.
- Đọc kỹ động từ trong phản hồi. “Báo là” thường cần câu mô tả để gửi cho người khác. “Giải thích” cần câu trả lời kỹ thuật. “Sửa” mới yêu cầu thay đổi hiện vật. Nếu người dùng vừa nêu triệu chứng vừa yêu cầu sửa, đưa cả hiện tượng và kết quả mong đợi vào prompt.

## Nối tiếp đúng trạng thái

- Khi việc phụ thuộc vào Git, chỉ đưa repo, nhánh hay commit đã xác định. Nếu trạng thái có thể đã đổi, nhờ người thực hiện kiểm tra repo app, submodule và thay đổi đang có trước khi thao tác. Với X-PIA, tạo nhánh mới mặc định từ `dev` của từng repo nếu người dùng chưa chỉ định base.
- Giữ ranh giới hành động đã giao. Nếu người dùng muốn dừng ở bản để review, ghi đúng điểm dừng. Giữ quyền build và xác minh đang áp dụng. Build Release cần người dùng cho phép rõ ràng trước khi thực hiện. Quyền commit, push, đổi nhánh hoặc thao tác môi trường được lấy từ yêu cầu thực tế.
- Trả một prompt dùng ngay. Khi cần mang sang chat khác, thêm mốc hiện tại, thay đổi mới và đầu ra cần bàn giao đủ để người nhận tiếp tục. Với lượt chỉ yêu cầu soạn prompt, dừng ở bản soạn.

## Ví dụ

> Tiếp tục từ bản PowerPoint giải thích thuật toán trước đó. Tạo bản tiếng Anh tập trung vào F01, F02, XA1 và XA2. Giới hạn nội dung ở ý tưởng, đầu vào, công thức và ví dụ tính tay. Minh họa F01/F02 bằng một phép tính so sánh và XA1/XA2 bằng một ma trận nhỏ. Đưa phần diễn giải dài vào speaker notes.
