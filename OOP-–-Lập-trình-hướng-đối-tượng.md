# 1./ Cơ bản về lập trình hướng đối tượng
  **Xuất phát từ hai hạn chế chính của phương pháp lập trình cấu trúc:**
<br>
<br>
* Không quản lí được sự thay đổi dữ liệu khi có nhiều chương trình cùng thay đổi một biến chung. Vấn đề này đặc biệt nghiêm trọng khi các ứng dụng ngày càng lớn, người ta không thể kiểm soát được sự truy nhập đến các biến dữ liệu chung.* <br>
* Không tiết kiệm được tài nguyên con người: Giải thuật gắn liền với cấu trúc dữ liệu, nếu thay đổi cấu trúc dữ liệu, sẽ phải thay đổi giải thuật, và do đó, phải viết lại mã chương trình từ đầu.

=> Để khắc phục được hai hạn chế này khi giải quyết các bài toán lớn, người ta xây dựng một phương pháp tiếp cận mới, là phương pháp lập trình hướng đối tượng, với hai mục đích chính:
<br>
* Đóng gói dữ liệu để hạn chế sự truy nhập tự do vào dữ liệu, không quản lí được. 

* Cho phép sử dụng lại mã nguồn, hạn chế việc phải viết lại mã từ đầu cho các chương trình.
<br>

**Việc đóng gói dữ liệu được thực hiện theo phương pháp trừu tượng hoá đối tượng thành lớp từ thấp lên cao như sau:**
<br>
* Thu thập các thuộc tính của mỗi đối tượng, gắn các thuộc tính vào đối tượng tương ứng.
* Nhóm các đối tượng có các thuộc tính tương tự nhau thành nhóm, loại bỏ bớt các
thuộc tính cá biệt, chỉ giữ lại các thuộc tính chung nhất. Đây được gọi là quá trình
trừu tượng hoá đối tượng thành lớp.
* Đóng gói dữ liệu của các đối tượng vào lớp tương ứng. Mỗi thuộc tính của đối tượng trở thành một thuộc tính của lớp tương ứng.
* Việc truy nhập dữ liệu được thực hiện thông qua các phương thức được trang bị cho lớp. Không được truy nhập tự do trực tiếp đến dữ liệu.
* Khi có thay đổi trong dữ liệu của đối tượng, ta chỉ cần thay đổi các phương thức truy nhập thuộc tính của lớp, mà không cần phải thay đổi mã nguồn của các chương trình sử dụng lớp tương ứng.
<br>

# 2./ Đặc trưng của lập trình hướng đối tượng 
## 2.1/ Tính đóng gói
* Dữ liệu luôn được tổ chức thành các thuộc tính của lớp đối tượng. Việc truy nhập đến dữ liệu phải thông qua các phương thức của đối tượng lớp.
* Phạm vi truy suất, 
## 2.2/ Tính kế thừa
* Việc sử dụng lại mã nguồn được thể hiện thông qua cơ chế kế thừa. Cơ chế này cho phép các lớp đối tượng có thể kế thừa từ các lớp đối tượng khác. Khi đó, trong các lớp kế thừa, có thể sử dụng các phương thức (mã nguồn) của các lớp bị kế thừa, mà không cần phải định nghĩa lại.
## 2.3/ Tính đa hình

## 2.4/ Tính trừu tượng
### 2.4.1./ Abstract class
- Là 1 lớp trừu tượng nó sẽ chứa các phương thức trừu tượng.
- Khi các class kế thừa lớp trừu tượng đó thì phải định nghĩa cho các phương thức trừu tượng của lớp abstract đó.
- 1 class thì chỉ được kế thừa 1 lớp trừu tượng.

**_Ví dụ: khai báo  abstract class_**

![absClss.png](https://sv1.uphinhnhanh.com/images/2019/01/20/absClss.png)

Trong 1 abstract class có thể khai báo cả thuộc tính và phương thức nhưng:
* Thuộc tính phải không được khai báo abstract
* Phương thức không được để private (để các lớp con kế thừa có thể là định nghĩa lại các hàm)
* Phương thức được khai báo abstract không được viết code thân hàm mà chỉ khai báo tên phương thức.
* Nếu không phải là phương thức abstract thì có thể code thân phương thức bình thường.
* Phương thức abstract chỉ được khai báo trong abstract class
* Không được khởi tạo 1 abstract class trong 1 abstract class.
* Các class khi kế thừa abstract class thì phải định nghĩa đầy đủ các phương thức abstract

![anh2.png](https://sv1.uphinhnhanh.com/images/2019/01/20/anh2.png)
![anh3.png](https://sv1.uphinhnhanh.com/images/2019/01/20/anh3.png)

- phần giới hạn phạm vi của phương thức trong abstract class có thể bỏ qua không khai báo, thì mặc định sẽ là public.
- khi kế thừa absstract class sử dụng từ khóa extends
### 2.4.2./ Interface
-Interface không phải là 1 lớp, nó được mô tả như là 1 bản thiết kế cho các đối tượng có chung cách thức hoạt động
- Interface không phải là 1 lớp nên không có khai báo các thuộc tính khởi tạo đối tượng, mà chỉ khai báo các phương thức.
- có thể khai biến cố định trong Interface như Hằng số
- Các phương thức trong interface chỉ được phép khai báo không được định nghĩa nó. Và trong interface thì phương thức mặc định là public.
- các lớp con kế thừa interface sẽ phải override lại tất cả các phương thức của interface.
- 1 lớp có thể kế thừa nhiều interface khác nhau bằng từ khóa implements
![anh4.png](https://sv1.uphinhnhanh.com/images/2019/01/20/anh4.png)

* Interface có thể kế thừa interface.

![anh5.png](https://sv1.uphinhnhanh.com/images/2019/01/20/anh5.png)

### 2.4.3./ sự khác nhau giữa interface và abstract class.

-**_Abstract class:_**
* là một class cha cho tất cả các class có cùng bản chất.

-**_Interface:_**
* có thể hoàn toàn khác nhau về bản chất. Hiểu đơn giản như một thằng con (child class) chỉ có thể là con của một thằng cha, có tính cách giống cha (abstract class) nó.
* Từ đó lớp dẫn xuất có thể kế thừa từ nhiều lớp Interface để bổ sung đầy đủ cách thức hoạt động của mình (đa kế thừa - Multiple inheritance).

