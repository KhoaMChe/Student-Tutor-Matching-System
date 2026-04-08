Giới thiệu hệ thống

Trong bối cảnh nhu cầu học tập và hỗ trợ học thuật ngày càng gia tăng, việc kết nối giữa sinh viên và giảng viên (hoặc trợ giảng) một cách hiệu quả là một vấn đề quan trọng. Tuy nhiên, trong thực tế, việc tìm kiếm người hướng dẫn phù hợp, đăng ký lịch học và trao đổi thông tin thường còn rời rạc, thiếu tính hệ thống và gây khó khăn cho cả hai phía.

Đề tài này tập trung xây dựng một hệ thống web nhằm hỗ trợ sinh viên đăng ký các buổi học kèm (tutor) và trao đổi trực tiếp với giảng viên hoặc trợ giảng. Hệ thống hướng tới việc tạo ra một nền tảng tập trung, giúp tối ưu hóa quá trình đăng ký, quản lý và giao tiếp trong môi trường học tập.

Mô tả bài toán

Bài toán đặt ra là xây dựng một hệ thống phần mềm dạng web cho phép:
  Sinh viên có thể đăng ký tài khoản, tìm kiếm tutor và gửi yêu cầu học kèm.
  Giảng viên hoặc tutor có thể quản lý các yêu cầu và phản hồi lại sinh viên.
  Hai bên có thể trao đổi thông tin một cách có tổ chức thông qua hệ thống.


Hệ thống cần đảm bảo các chức năng cơ bản như xác thực người dùng, quản lý phiên đăng nhập, xử lý dữ liệu và cung cấp các API để giao tiếp giữa frontend và backend.

Kiến trúc hệ thống

Hệ thống được xây dựng theo mô hình client-server, bao gồm hai thành phần chính:

Frontend

Phần giao diện người dùng được thiết kế bằng công cụ Figma. Việc sử dụng Figma giúp xây dựng các luồng tương tác rõ ràng, đảm bảo trải nghiệm người dùng trước khi triển khai thực tế. Giao diện tập trung vào sự đơn giản, dễ sử dụng và phù hợp với nhu cầu đăng ký học kèm của sinh viên.

Backend

Phần backend được xây dựng bằng ngôn ngữ Python sử dụng framework Flask. Đây là một framework nhẹ, phù hợp cho việc phát triển các ứng dụng web dạng API.

Các thư viện chính được sử dụng bao gồm:

Flask: Xây dựng server và xử lý request/response.
Flask SQLAlchemy: Quản lý cơ sở dữ liệu.
Flask CORS: Hỗ trợ giao tiếp giữa frontend và backend.
datetime: Xử lý thời gian và phiên đăng nhập.


Cơ sở dữ liệu

Hệ thống sử dụng Flask-SQLAlchemy để quản lý dữ liệu. Các bảng chính bao gồm:

Bảng người dùng (User): lưu thông tin đăng nhập và vai trò (sinh viên hoặc tutor).
Bảng courses: lưu thông tin chi tiết về môn học.
Bảng đăng ký (Registrations): lưu các yêu cầu học kèm của sinh viên.
Bảng classes: lưu thông tin về lớp học, thời gian đăng kí và phòng học

Cơ sở dữ liệu được thiết kế theo hướng đảm bảo tính nhất quán và dễ mở rộng.

Chức năng chính của hệ thống

Quản lý người dùng

Hệ thống cho phép người dùng đăng ký và đăng nhập. Sau khi đăng nhập, thông tin phiên được lưu trữ thông qua session để duy trì trạng thái người dùng.

Đăng ký học kèm

Sinh viên có thể gửi yêu cầu đăng ký học kèm đến tutor. Các yêu cầu này được lưu trữ trong hệ thống và có thể được tutor xem và xử lý.

Quản lý yêu cầu

Tutor có thể xem danh sách các yêu cầu từ sinh viên và đưa ra phản hồi tương ứng. Điều này giúp tạo ra một quy trình tương tác rõ ràng giữa hai phía.

Giao tiếp giữa frontend và backend

Hệ thống sử dụng các API theo chuẩn RESTful để trao đổi dữ liệu giữa frontend và backend. Thư viện Flask-CORS được sử dụng để cho phép frontend truy cập tài nguyên từ backend một cách an toàn.

Bảo mật và quản lý phiên

Hệ thống sử dụng session để quản lý trạng thái đăng nhập của người dùng. Ngoài ra, các decorator được sử dụng để kiểm soát quyền truy cập vào các API, đảm bảo chỉ những người dùng đã xác thực mới có thể sử dụng các chức năng quan trọng.

Hệ thống đã xây dựng thành công một nền tảng cơ bản cho việc kết nối giữa sinh viên và tutor. Thông qua việc áp dụng mô hình client-server và các công nghệ web hiện đại, hệ thống đáp ứng được các yêu cầu về quản lý người dùng, đăng ký học kèm và giao tiếp.

Trong tương lai, hệ thống có thể được mở rộng thêm các chức năng như chat thời gian thực, triển khai trên nền tảng cloud hoặc tích hợp giao diện frontend thực tế bằng các framework hiện đại như React.

## Setup

# Chạy server

  `cd be` <br> 
  `python -m venv .venv` <br>
  `.venv\Scripts\Activate.ps1` HOẶC `.venv\bin\activate`<br>
  `pip install -r requirements.txt`<br>
  `python app.py`

# Chạy app
  `cd FE` <br>

  Run `npm i` to install the dependencies. <br>

  Run `npm run dev` to start the development server.

