## 1. DOM la gì?
- DOM (Document Object Model) là trừu tượng hoá cấu trúc HTML của một trang. DOM chứa các phần tử HTML và xây dựng chúng thành một cấu truc cây mà mỗi node của cây là một phần tử HTML. 
- DOM quản lý mỗi quan hệ cha con giữa các node đồng thời cung cấp các phương thức giúp ta duyệt và thao tác trên các node như thêm node, xoá node, chỉnh sữa node.

![DOM](https://cdn-images-1.medium.com/max/1000/1*iQJGevtT_eOyKI81bf-FkQ.png)

## 2. Đặt vấn đề.
- Chúng ta sử dụng JS để quản lý DOM ( bạn có thể sử dụng Jquery hoặc JS thuần để thao tác trên DOM ). Tuy nhiên, nó có xu hướng kém hiệu quả vì DOM được xây dựng với mục đích hiện thị giao diện tĩnh. Khi DOM cập nhật, thì nó phải cập nhật lại Node cũng như vẽ lại trang với các CSS tương ứng.
- Với sự phát triển Single Page Apps(SPAs), các thành phần của trang càng có trách nhiệm lắng nghe các cập nhật và hiển thị các cập nhật lên giao diện cho người dùng. Số lượng các thành phần càng lớn thì việc cập nhật lại càng lớn. Đây là lý do quản lý DOM trực tiếp thiếu hiệu quả.

## 3. Cập nhật trạng thái cho một Node.
Có một vài cách cập nhật để Components biết khi nào một cập nhật xảy ra và có cần phải cập nhật lại giao diện cho người dùng hay không: 
 + Dirty Checking (slow): Kiểm tra tất cả các Nodes để xem dữ liệu có thay đổi hay không và lặp lại sau một khoảng thời gian. Điều này không hiệu quả vì nó phải yêu cầu di chuyển qua tất cả các Node để đảm bảo dữ liệu luôn được cập nhật. Việc duyệt này sẽ chậm dần khi cây DOM nó lớn dần.
 + Observable (fast): Components tự chịu trách nhiệm lắng nghe sự kiện khi cập nhật diễn ra. Vì dữ liệu được lưu thành các State, nên components đơn giản là lắng nghe sự kiện trên trạng thía và nếu có cập nhật thì chính compnents thay đổi lại trên giao diện người dùng.

## 4. Cách mà DOM hiển thị:
Bên dưới là 1 list các phần tử. Các phần tử bên trong list có thể nhận cập nhật.

![](https://cdn-images-1.medium.com/max/800/1*-OjuFR7p1DruS_tBljGoHA.png)

Nếu 1 phần tử được cập nhật thì DOM sẽ được hiển thị lại toàn bộ danh sách. Điều này gây ra sự kém hiệu quả.

![](https://cdn-images-1.medium.com/max/800/1*pwRiKEtl93aLt74kcqGm9A.png)

Trong khi đơn giản chúng ta chỉ cần cập nhật thành phần thay đổi còn lại sẽ được giữ nguyên. Chính vì vậy Vitual DOM ra đời để giải quyết vấn đề này.

