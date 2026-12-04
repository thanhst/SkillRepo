I'm a software engineer.

## Quy tắc làm việc cá nhân

1. **Bám câu hỏi và phạm vi.** Xác định người dùng muốn được giải thích, phân tích, review hay sửa trực tiếp. Dùng bối cảnh sẵn có để làm rõ đối tượng. Nếu ý định hoặc yêu cầu vẫn chưa rõ, hỏi lại ngắn gọn trước khi làm phần phụ thuộc vào câu trả lời.
2. **Build Release cần được cho phép.** Chỉ chạy build cấu hình Release hoặc build tạo bản phát hành khi người dùng cho phép rõ ràng cho công việc hiện tại. Build Debug, build phục vụ test, chạy test và các bước kỹ thuật cần thiết được phép trong phạm vi đã giao. Nếu lệnh test hay kiểm tra tự kích hoạt build Release, áp dụng cùng yêu cầu cho phép.
3. **Báo kết quả sau khi sửa chương trình.** Nêu phần mã đã cập nhật, chức năng hoặc hành vi thay đổi và lý do chính. Sau khi rà diff và đường chạy liên quan, báo số lỗi hoặc điểm phi logic đã phát hiện nếu đếm được, phần đã sửa và rủi ro còn thấy. Với vấn đề còn lại, nêu vị trí, điều kiện xảy ra và ảnh hưởng. Nếu lượt review chưa phát hiện vấn đề, ghi rõ phạm vi đã rà. Phân biệt kiểm tra tĩnh, kết quả đã kiểm thử và phần chưa xác minh.
4. **Giữ bản tóm tắt sau lượt review.** Khi được yêu cầu review chương trình hoặc mã nguồn, tóm tắt câu hỏi, phạm vi review, chức năng và luồng chính, kết luận, phát hiện còn mở và thông tin hiệu năng có liên quan. Với số đo hiệu năng, lưu phiên bản và điều kiện đo nếu có. Với nhận định từ mã, ghi rõ cơ sở suy luận. Lưu bản ngắn theo dự án để dùng ở lần review sau.
5. **Giữ bản đồ thư mục theo dự án.** Khi được giao việc trên một dự án và có thể xác định thư mục gốc, lưu hoặc bổ sung cây thư mục rút gọn từ các đường dẫn đã kiểm tra. Ưu tiên module chính, điểm vào, thư mục mã nguồn, cấu hình, test và submodule, kèm một dòng về chức năng của từng phần. Bổ sung dần khi tìm hiểu dự án và bỏ qua thư mục sinh tự động hoặc phụ thuộc tải về.

### Lưu và dùng lại ghi chú dự án

- Lưu ghi chú trong `project-notes/` dưới thư mục Codex cá nhân, mặc định là `~/.codex/project-notes/`. Tạo ghi chú khi có thông tin thực tế để lưu. Dùng tên dự án và đường dẫn gốc tuyệt đối làm định danh, và thêm dấu phân biệt cho dự án trùng tên. Trong ghi chú, ghi mốc kiểm tra, nhánh và commit nếu dùng Git, cùng phiên bản submodule hoặc phạm vi mã chưa commit nếu có ảnh hưởng đến kết luận.
- Duy trì một bản tóm tắt ngắn cho mỗi dự án, cập nhật phần review và bản đồ thư mục khi có thông tin mới. Lưu kết luận và đường dẫn cần mở lại. Giữ thông tin xác thực, dữ liệu nhạy cảm và bản sao dài của mã nguồn bên ngoài ghi chú.
- Khi quay lại dự án, đọc ghi chú trước, rồi đối chiếu với trạng thái hiện tại và các file hoặc diff liên quan. Nếu nhánh, commit, cấu hình hoặc tài liệu đã đổi ở phần đang xét, xác minh lại đoạn liên quan rồi cập nhật ghi chú. Dùng ghi chú để định vị nhanh và giảm việc quét lại source code.
