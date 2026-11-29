**++Thiết kế chatbot phân tích dữ liệu và dashboard trên Azure++**  
  
Khách hàng muốn nhân viên tự tra cứu số liệu bán hàng bằng tiếng Anh, nhận dashboard trực tiếp khi cần biểu đồ và lưu dashboard để dùng lại. Khách hàng có kho dữ liệu khoảng 100 triệu giao dịch, cập nhật mỗi giờ. Nhóm cung cấp trước sơ đồ bảng, quan hệ giữa các bảng, danh mục chỉ số đã thống nhất và quy tắc phân loại dữ liệu. Lưu ý: các trường và chỉ số có thể thay đổi trong tương lai.  
  
**Yêu cầu chức năng**  
  
Người dùng hỏi bằng tiếng Anh và có thể hỏi tiếp dựa trên câu trước. Ví dụ: “Doanh thu thuần theo tháng của từng vùng trong hai quý gần nhất là bao nhiêu?”, rồi “Chỉ giữ US central và thêm tỷ lệ hoàn hàng.”  
  
Nếu câu trả lời cần biểu đồ, hệ thống tạo và hiển thị ngay dashboard chứa biểu đồ trong kết quả câu hỏi. Ví dụ “Plot monthly net revenue by region.” Nếu người dùng hỏi để tra cứu hoặc giải thích số liệu, hệ thống trả lời bằng văn bản. Ví dụ “What was net revenue in US Central last month?” Cả hai dạng kết quả đều kèm định nghĩa chỉ số, bộ lọc và thời điểm dữ liệu. Nếu câu hỏi nghiệp vụ có nhiều cách hiểu, chatbot đưa ra lựa chọn. Nếu thiếu dữ liệu, chatbot báo rõ.  
  
Người dùng có thể lưu dashboard vừa tạo để mở lại và chia sẻ trong tổ chức. Ban điều hành xem được mọi vùng. Quản lý vùng chỉ xem được các vùng mình phụ trách. Dashboard, biểu đồ và câu trả lời luôn áp dụng quyền hiện tại của người xem.  
  
**Yêu cầu phi chức năng**  
  
Hạng mục  
  
**Tiêu chí nghiệm thu**  
  
Nền tảng  
  
Triển khai ứng dụng và phần xử lý AI trên Microsoft Azure. Đăng nhập bằng Microsoft Entra ID. Nam chọn và giải thích các dịch vụ Azure phù hợp.  
  
Dữ liệu gửi tới LLM  
  
Dữ liệu nhạy cảm tuyệt đối không được gửi tới LLM, kể cả khi mô hình chạy trên Azure và người dùng có quyền xem dữ liệu đó. Quy tắc áp dụng cho câu hỏi người dùng nhập, lịch sử hội thoại, ví dụ dữ liệu, kết quả truy vấn và nội dung truyền qua công cụ. Ứng dụng kiểm tra dữ liệu trước mỗi lần gọi mô hình. Chỉ gửi nội dung đã được xác định là an toàn. Nếu chưa xác định được, chặn phần nội dung đó. Số liệu tổng hợp cũng phải qua kiểm tra phân loại. Kết quả nhạy cảm mà người dùng có quyền xem được xử lý và hiển thị qua ứng dụng, ngoài luồng LLM.  
  
**Bảo mật hệ thống**  
  
Ứng dụng chỉ có quyền đọc kho dữ liệu. Kiểm tra quyền phía máy chủ, chạy các thành phần xử lý nội bộ và truy cập kho qua mạng riêng, mã hóa khi truyền và khi lưu. Dữ liệu khách hàng không được dùng để huấn luyện mô hình.  
  
**Tải và tốc độ**  
  
40 người dùng gửi câu hỏi cùng lúc, gồm 20 yêu cầu tạo dashboard và 20 câu hỏi trả lời bằng văn bản. Trong từng nhóm, ít nhất 95% yêu cầu hoàn tất trong 15 giây kể từ lúc gửi: dashboard mới hiển thị đủ biểu đồ hoặc câu trả lời văn bản hiển thị đầy đủ. Khi mở lại dashboard đã lưu có sáu biểu đồ, ít nhất 95% lượt mở hiển thị đủ biểu đồ trong 8 giây.  
  
**Thu hồi quyền và kiểm toá**
  
Quyền bị thu hồi có hiệu lực trong 5 phút, áp dụng cả với dashboard đã chia sẻ và kết quả lưu đệm. Lưu nhật ký kiểm toán 90 ngày, ghi người yêu cầu, thời điểm, phạm vi và quyết định truy cập. Tránh ghi dữ liệu kinh doanh thô.  
  
**Độ mới và độ đúng**  
  
Dashboard phản ánh dữ liệu mới trong 15 phút sau khi kho cập nhật. Bộ câu hỏi chuẩn phải khớp với báo cáo đối chiếu về giá trị, kỳ báo cáo và phạm vi dữ liệu.  
  
**Vận hành và phục hồi**  
  
Mục tiêu sẵn sàng 99,5% mỗi tháng. Với sự cố thuộc phạm vi ứng dụng, khôi phục trong 2 giờ và mất tối đa 24 giờ thay đổi dashboard đã lưu.