---
name: calibrate-verification-prompt
description: Hiệu chuẩn prompt kiểm tra hoặc nghiệm thu kỹ thuật. Dùng khi người dùng muốn viết yêu cầu review, tái hiện lỗi, đối chiếu phiên bản hoặc xác định bằng chứng để chốt kết quả.
---

# Hiệu chuẩn prompt xác minh

Chuyển “đã ổn chưa?” thành một yêu cầu có thể kiểm tra. Chọn loại bằng chứng phù hợp với hành vi cần xác nhận.

## Từ nhận xét tới tiêu chí

- Ghi rõ đối tượng, triệu chứng đã quan sát, kết quả mong đợi và điều kiện tái hiện có sẵn. Với hồi quy, ghi cả phiên bản, thiết bị hoặc cấu hình có hành vi tốt và điều kiện xuất hiện lỗi. Thêm một trường hợp đối chứng khi lỗi chỉ ảnh hưởng một nhóm.
- Khi so sánh hình ảnh, thuật toán hoặc hiệu năng, chỉ ra dữ liệu và cấu hình cần giữ giống nhau, cùng yếu tố cần thay đổi. Tách ngưỡng hiển thị, dữ liệu được lưu và giá trị lúc chạy nếu chúng có thể khác nhau. Với kỳ vọng định tính như “mượt hơn”, yêu cầu đối chiếu đúng ảnh, ROI, mức zoom và bản tham chiếu nếu có. Dùng ngưỡng định lượng khi người dùng đã cung cấp hoặc có chuẩn đáng tin cậy.
- Nếu chỉ có hiện tượng, yêu cầu người thực hiện báo giả thuyết dưới dạng giả thuyết. Nêu bằng chứng nào sẽ xác nhận hoặc bác bỏ, chẳng hạn log, ảnh đối chiếu hoặc kết quả chạy trên thiết bị đúng loại.

## Điểm dừng và bàn giao

- Đặt rõ chế độ người dùng muốn như viết kịch bản test, review tĩnh hoặc chạy kiểm tra. Khi được giao chạy kiểm tra, có thể dùng build Debug, build phục vụ test và các test liên quan trong phạm vi công việc. Build Release cần người dùng cho phép rõ ràng trước khi thực hiện. Nếu người dùng giữ lại một bước xác minh, bàn giao kịch bản và kết quả mong đợi cho bước đó.
- Yêu cầu kết quả cho từng trường hợp, phiên bản thực sự được kiểm tra và bằng chứng đi kèm nếu có. Với mục còn thiếu dữ liệu hoặc môi trường, ghi trạng thái chưa xác minh và cách kiểm tra tiếp. Với lượt chỉ yêu cầu soạn prompt, dừng ở bản soạn.

## Ví dụ

> Soạn kịch bản kiểm tra lỗi app đích mở fullscreen. Trên cùng thiết bị và cấu hình, thử app bị ảnh hưởng và một app vẫn mở nổi, dùng bản có lỗi và bản từng mở nổi được. Ghi chế độ mở, phiên bản, kết quả mong đợi và kết quả quan sát cho mỗi lần thử. Nêu phần xác nhận được từ code và phần cần chạy trên máy thật.
