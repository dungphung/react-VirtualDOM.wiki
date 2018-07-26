## 1. DOM la gì?
- DOM (Document Object Model) là một trừu tượng của một văn bản có cấu trúc. Đối với Web developer thì cấu trúc văn bản này là HTML và `DOM` là cách gọi đơn giản của `DOM`. Mỗi phần tử trong HTML trở thành nodes trong `DOM`. 
- DOM quản lý mỗi quan hệ cha con giữa các node đồng thời cung cấp các phương thức giúp duyệt và thay đổi trên các node như thêm node, xoá node, chỉnh sữa node ( `getElementById`, `removeChild` ).


![DOM](https://cdn-images-1.medium.com/max/1000/1*iQJGevtT_eOyKI81bf-FkQ.png)

## 2. Đặt vấn đề.

![](http://mateoclarke.com/public/images/browser-rendering.png)

Bên trên là quá trình hiển thị một trang lên trình duyệt. HTML được chuyển qua DOM tree kết hợp cùng với CSSDOM để tạo ra `Render Tree` sau đó sẽ được Layout (reflow) và Paint để hiển thị lên trình duyệt. 

Khi một phần tử trong thay đổi nó có thể làm cả quá trình này bắt đầu lại tự đầu chính là việc render lại toàn bộ trang. Chính vấn đề này gây ra chậm cho DOM.

## 3. Cập nhật trạng thái cho một Node.
Có vài cách để biết được node đó cập nhật hay không: 

 + Dirty Checking (slow): Kiểm tra từng các Nodes ở trong `DOM Tree` để xem dữ liệu có thay đổi hay không và lặp lại sau một khoảng thời gian. Điều này không hiệu quả mặc dù DOM được xây dựng theo dạng tree giúp cho việc duyệt sẽ dễ dàng hơn nhưng không có nghĩa là nhanh hơn. Quá trình này sẽ kéo dài nếu cây `DOM Tree` trở nên lớn hơn với các trang web dạng `SINGLE PAGE`.

 + Observable (fast): `DOM tree` được chia ra làm các component. Mỗi component sẽ tự quản lý trạng thái của mình và tự chịu trách nhiệm lắng nghe sự kiện. Khi sự khi xảy ra các component sẽ biết và tự thay đổi và hiển thị lại trên giao diện người dùng mà không ảnh hưởng tới các component khác.

## 4. Cách mà DOM hiển thị:

Bên dưới là 1 list các phần tử. Các phần tử bên trong list có thể nhận cập nhật.

![](https://cdn-images-1.medium.com/max/800/1*-OjuFR7p1DruS_tBljGoHA.png)

Nếu 1 phần tử được cập nhật thì DOM sẽ được hiển thị lại toàn bộ danh sách nó gây ra sự kém hiệu quả.

![](https://cdn-images-1.medium.com/max/800/1*pwRiKEtl93aLt74kcqGm9A.png)

Trong khi đơn giản chúng ta chỉ cần cập nhật thành phần thay đổi còn lại sẽ được giữ nguyên. Chính vì vậy Vitual DOM ra đời để giải quyết vấn đề này.

