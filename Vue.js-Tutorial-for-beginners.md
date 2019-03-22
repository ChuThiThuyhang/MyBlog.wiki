![Vuejs](https://adrianmejia.com/images/vuejs-vuerouter-tutorial-todo-app-large.jpg)
<br>
Trong bài viết này sẽ giúp các bạn có cái nhìn tổng quan về những cái cơ bản nhất của framework VueJs. Song song với những kiến thức cơ bản được nhắc tới thì có kèm theo cả hướng dẫn cài đặt, thực hành làm 1 giao diện đơn giản. 
<br>
Cách tốt nhất để học 1 framework mới đó là song song với việc học đọc tài kiệu thì kèm theo thực hành ứng dụng vào xây dựng lên 1 ứng dụng, website thì chúng ta sẽ hiểu hơn về những gì chúng ta học, biết cách vận dụng vào thực tế. 
<br> 
1. Cài đặt môi trường
- Đầu tiên sẽ chúng ta sẽ bắt đầu với các thẻ HTML cơ bản và file CSS mà chưa sử dụng đến JavaScript.
- Tạo project đầu tiên:

`git clone https://github.com/amejiarosario/vue-todo-app.git`<br>
`cd vue-todo-app`<br>
`git checkout start-here`<br>
`npm install`<br>
`npm start`

Trước khi chạy `npm install` `npm start` thì cần phải install npm các bạn có thể tham khảo cách cài đặt ở đây https://www.rosehosting.com/blog/install-npm-on-ubuntu-16-04/ (tùy vào từng hệ điều hành sẽ có cách cài đặt khác nhau, hiện tại mình HDH mình đang sử dụng là Ubuntu 16-04).

Sau khi chạy **npm start**, kiểm tra trình duyệt local ở địa chỉ http://127.0.0.1:8080 và web app sẽ được hiển thị
![](https://adrianmejia.com/images/todo-app.jpg)
Hiện tại mới chỉ là bước đầu build project, các thực hiên chỉnh sửa hay xóa thêm mới trên todo-app vẫn chưa thể được kích hoạt. Để kích hoạt các button và có thể sửa xóa hay thêm ở trên giao diện cần phải thực hiện thêm các cài đặt sau.
1.1. Package.json
app.js

"dependencies": {
  "todomvc-app-css": "2.1.2",
  "vue": "2.5.17",
  "vue-router": "3.0.1"
},
"devDependencies": {
  "live-server": "1.2.0"
}