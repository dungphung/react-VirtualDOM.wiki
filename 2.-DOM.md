## 1. DOM la gì?
- DOM (Document Object Model) là một trừu tượng của một văn bản có cấu trúc. Đối với Web developer thì cấu trúc văn bản này là `HTML`. Mỗi phần tử trong `HTML` trở thành `Node` trong `DOM`. 
- DOM quản lý mỗi quan hệ cha con giữa các node đồng thời cung cấp các phương thức giúp truy xuất và thay đổi trên các `Node` như thêm, xoá, chỉnh sữa `Node` ( `getElementById`, `removeChild`, `getElementsByTagName`, `setAttribute` ). [Tìm hiểu thêm....](https://thachpham.com/web-development/javascript/dom-trong-javascript-can-ban.html)

![DOM](https://cdn-images-1.medium.com/max/1000/1*iQJGevtT_eOyKI81bf-FkQ.png)

## 2. Vấn đề của DOM.
Mỗi lần cần truy xuất vào 1 `Node` để thực hiện các thao tác đọc thuộc tính hay className hoặc lấy cái `Node` con thì trình duyệt phải kiểm tra, phân tích một lượng lớn thuộc tính và giá trị cho mỗi `Node`. Các trình duyệt hiện đại thì đều nhanh và hiệu quả khi thực hiện các việc này nhưng vấn đề sẽ nảy sinh khi bạn thử và thao tác một lượng lớn các `Node`.

![](http://mateoclarke.com/public/images/browser-rendering.png)

Bên trên là các bước để trình duyệt hiển thị một trang web: 
- Đầu tiên  HTML và CSS sẽ lần lượt được chuyển đổi thành `DOM Tree` và `CSSOM Tree`.
- Sau đó  `DOM Tree` và `CSSOM Tree` sẽ được mapping nhau để tạo nên `Render Tree`.
- Sau khi có được `Render Tree` trình duyệt sẽ thực hiện quá trình `Layout(reflow)` tính toán vị trí và kích thước của các element trong `Render Tree`.
- Cuối cùng là quá trình `Pain` giúp các element này hiển thị giao diện lên trình duyêt.

Với mỗi lần cập nhật lại thuộc tính hay chỉnh sữa nội dụng của `Node` ngoài các thao tác tìm kiếm chỉnh sữa lại `Node` thì trình duyệt phải tính toán và hiển thị lại `Node` đã thay đổi. Tuỳ vào mức độ chỉnh sữa mà trình duyệt sẽ chạy lại các bước ở trên.

## 3. Ví dụ

Bên dưới là 1 list các phần tử. Các phần tử bên trong list có thể nhận cập nhật.

![](https://cdn-images-1.medium.com/max/800/1*-OjuFR7p1DruS_tBljGoHA.png)

Nếu 1 phần tử được cập nhật thì chúng ta phải duyệt qua các node trong DOM để biết phần từ nào cần thay đổi. Nếu việc cập nhật này thay đổi màu sắc và vị trí thì trình duyệt sẽ phải render lại toàn bộ danh sách.

![](https://cdn-images-1.medium.com/max/800/1*pwRiKEtl93aLt74kcqGm9A.png)

Trong khi đơn giản chúng ta chỉ cần cập nhật thành phần thay đổi còn lại sẽ được giữ nguyên và Vitual DOM ra đời để giải quyết vấn đề này.

## 4. Nguồn:
- Quá trình hiển thị 1 trang web: https://developers.google.com/web/fundamentals/performance/critical-rendering-path/constructing-the-object-model.


