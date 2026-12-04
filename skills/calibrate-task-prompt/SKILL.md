---
name: calibrate-task-prompt
description: Hiệu chuẩn prompt ban đầu cho câu hỏi kỹ thuật, nghiên cứu, lập trình hoặc tài liệu. Dùng khi người dùng muốn soạn prompt, góp ý prompt hoặc làm rõ đầu bài trước khi giao việc.
---

# Hiệu chuẩn prompt đầu bài

Viết một prompt có thể gửi ngay. Giữ cách hỏi ngắn và cụ thể của người dùng. Tận dụng ngữ cảnh đang có, ưu tiên các chi tiết khiến cách làm hoặc đầu ra thay đổi.

## Mục đích và phạm vi

- Bắt đầu bằng động từ đúng ý định như giải thích, điều tra, so sánh, đề xuất, sửa hoặc tạo tài liệu. Nếu người dùng muốn hiểu cơ chế, giữ prompt ở mức phân tích. Nếu người dùng giao thiết kế từ đầu, nêu yêu cầu nghiên cứu kiến trúc và cân nhắc lựa chọn phù hợp trước khi triển khai.
- Gắn yêu cầu với đối tượng người nhận cần kiểm tra như hành vi UI, input, log, file, recipe, phiên bản hoặc nhánh. Giữ riêng câu mô tả quan sát và câu nêu giả thuyết. Dùng ví dụ người dùng đã đưa, nhất là một thao tác cụ thể hoặc cặp trường hợp có kết quả khác nhau.
- Chốt đầu ra ở mức vừa đủ. Với giải thích thuật toán, xác định phần cần hiểu như dữ liệu đầu vào, công thức, ví dụ tính tay hoặc hành vi trên một trường hợp cụ thể. Với tài liệu, làm rõ độc giả, ngôn ngữ của tài liệu, định dạng và độ sâu theo thông tin đã có. Với sửa mã, nêu hành vi mong đợi và ràng buộc tác động đến cách sửa.

## Hoàn thiện đầu bài

- Giữ các yêu cầu đã chốt và chỉ thêm giả định khi có căn cứ. Hỏi một câu ngắn nếu câu trả lời sẽ đổi loại công việc, đối tượng cần xử lý hoặc tiêu chí quan trọng. Với chi tiết phụ, dùng mặc định hợp lý hoặc ghi một chỗ cần điền khi người nhận khó tự suy ra.
- Khi build có liên quan, ghi quyền hiện tại. Build Debug và build phục vụ test được phép trong phạm vi đã giao. Build Release cần người dùng cho phép rõ ràng trước khi thực hiện. Với X-PIA, nếu yêu cầu có tạo nhánh mới, dùng `dev` làm base mặc định và yêu cầu xác nhận base riêng của repo app và submodule. Áp dụng base được chỉ định trong yêu cầu nếu có.
- Trả prompt hoàn chỉnh trước. Nếu người dùng muốn góp ý, nêu ngắn điểm nào trong prompt ban đầu dễ dẫn đến một kết quả khác. Với lượt chỉ yêu cầu soạn prompt, dừng ở bản soạn.

## Ví dụ

> Giải thích F01 và F02 dùng Basic Threshold và Ref Threshold thế nào. Lần theo lúc bấm Auto, Apply và khi inspect một ảnh khác dùng cùng recipe. Cho một ví dụ số, kèm giá trị hiển thị trên UI và ngưỡng thực tế dùng để inspect.
