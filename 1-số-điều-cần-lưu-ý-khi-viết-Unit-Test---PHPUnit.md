Viết Unit Test là 1 việc hết sức cần thiết khi phát triển phần mềm. UnitTest cho chúng ta biết được code của phần mềm hay Website đang chạy đúng logic hay không góp phần giảm thiểu số lượng Bug 1 cách tối đa. Viết được càng nhiều UnitTest cho phần mềm thì kết quả của phần mềm đó càng tốt.

Với những member mới bắt tay vào viết UnitTest sẽ có những cái bỡ ngỡ khiến quá trình viết UnitTest gặp khó khăn. Dưới đây là 1 số điểm cơ bản cần biết để chúng ta viết Test dễ dàng hơn.

Điều đầu tiên chúng ta cần biết 1 UnitTest mục đích nó để làm gì?
Như ở trên đầu mình đã trình bày, Unit Test cơ bản là để kiểm tra các function code đã viết ra để tạo lên phần mềm hay Website có chạy đúng logic không, đúng spec mà khách hàng đưa ra không. Chúng ta định nghĩa ra các TestCase theo spec hay mô tả phần mềm có sẵn, dùng các TestCase để kiểm tra các function.

Để triển khai được UnitTest cho 1 function, cần xác định sẽ test case nào theo spec, TestCase cần có của case đó. Từ TestCase xác định được dữ liệu đầu vào, dữ liệu đầu ra. TestCase và UnitTest phù hợp sẽ cho chúng ta biết được tình trạng code đang đúng theo spec hay không. Từ đó, nếu có sai sót thì dev sẽ dễ dàng khoanh vùng và kịp thời tìm ra lỗi sai. 

Ví dụ: 