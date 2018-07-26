## 1. DOM la gì?
- DOM (Document Object Model) là một trừu tượng của một văn bản có cấu trúc. Đối với Web developer thì cấu trúc văn bản này là HTML và `DOM` là cách gọi đơn giản của `DOM`. Mỗi phần tử trong HTML trở thành nodes trong `DOM`. 
- DOM quản lý mỗi quan hệ cha con giữa các node đồng thời cung cấp các phương thức giúp duyệt và thay đổi trên các node như thêm node, xoá node, chỉnh sữa node ( `getElementById`, `removeChild` ).


![DOM](https://cdn-images-1.medium.com/max/1000/1*iQJGevtT_eOyKI81bf-FkQ.png)

## 2. Đặt vấn đề.

![](http://mateoclarke.com/public/images/browser-rendering.png)

Bên trên là quá trình hiển thị một trang lên trình duyệt:
- Đầu tiên  HTML và CSS sẽ lần lượt được chuyển đổi thành `DOM Tree` và 'CSSOM Tree`.
- Sau đó  `DOM Tree` và 'CSSOM Tree` sẽ được mapping nhau để tạo nên `Render Tree`.
- Sau khi có được `Render Tree` trình duyệt sẽ thực hiện quá trình Layout(reflow) tính toán vị trí hiển thị của các element trong `Render Tree`.
- Cuối cùng là quá trình Pain giúp các element này hiển thị giao diện lên trình duyêt.

Điều làm quá trình kém hiểu quả ở đây là bất cứ khi nào DOM thay đổi thì trình duyệt cần phải tính toán lại CSS, thực hiện Layout rồi repain lại trang web. Nó sẽ chiếm một khoảng thời gian nhất đinh.


## 3. Ví dụ

Bên dưới là 1 list các phần tử. Các phần tử bên trong list có thể nhận cập nhật.

![](https://cdn-images-1.medium.com/max/800/1*-OjuFR7p1DruS_tBljGoHA.png)

Nếu 1 phần tử được cập nhật thì chúng ta phải duyệt qua các node trong DOM để biết phần từ nào cần thay đổi. Việc này sẽ kém hiệu quả nếu như việc cập nhật này liên tục diễn ra. Quá trình hiển thị ở trên có thể diễn ra liên tục:

![](https://cdn-images-1.medium.com/max/800/1*pwRiKEtl93aLt74kcqGm9A.png)

Trong khi đơn giản chúng ta chỉ cần cập nhật thành phần thay đổi còn lại sẽ được giữ nguyên. Chính vì vậy Vitual DOM ra đời để giải quyết vấn đề này.

