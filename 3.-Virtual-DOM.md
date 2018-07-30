## 1. Giới thiệu: 
- Virtual DOM một cách đơn giản là bản copy của DOM. Nó đại diện cho `DOM` thật lưu trong trong bộ nhớ và đồng bộ `DOM` "thực" thông qua thư viện `ReactDom`. Quá trình này được gọi là [Reconciliation](https://reactjs.org/docs/reconciliation.html).
- Virtual DOM có tất cả thuộc tính như một `DOM` thật nhưng không có khả năng thay đổi hiển thị như DOM thật.
- Virtual DOM nhanh và hiểu quả vì nó nhẹ. Nó sẽ được tạo lại sau mỗi lần render lại.

## 2. Snapshots and Diffing: 
React sẽ lưu lại trạng thái `Virtual Dom` ngay trước khi áp dụng bất cứ cập nhật nào rồi từ đó sẽ so sánh trạng thái này với các lần cập nhật tiếp theo trước khi áp dụng thay đổi.

![](https://cdn-images-1.medium.com/max/2000/1*jTi1Isg_T_N7LmAioCNzVg.png)

Khi cập nhật được đưa tới cho `Virtual Dom`, `React` sẽ thực hiện qúa trình gọi là [Reconciliation](https://reactjs.org/docs/reconciliation.html) - sử dụng thuật toán 'Diffing' để so sánh sánh đối chiếu sự thay đổi để biết cập nhật diễn ra ở phần tử nào. Sau đó React chỉ cập nhật lại đúng phần tử đã thay đổi, những phần còn lại sẽ được giữ nguyên.

![](https://cdn-images-1.medium.com/max/800/1*zx3fkmfL4UzlcGYIfyjMGA.png)


## 3. Nguồn: 
- [Virtual Dom](https://reactjs.org/docs/faq-internals.html)
- https://stackoverflow.com/questions/21109361/why-is-reacts-concept-of-virtual-dom-said-to-be-more-performant-than-dirty-mode
- 