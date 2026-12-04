# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
<!-- Với danh sách today có 4 đơn, điều kiện là i<3 -> biến i chỉ chạy các giá trị 0, 1, 2 -->
<!-- Đơn hàng đứng ở vị trí cuối cùng 'không bao giờ được xét' vì khi tăng lên bằng 3 thì điều kiện 3<3 sai và vòng lặp thoát ngay -->

## 2. Bảng chạy tay lần tra DH0903
<!-- Danh sách week gồm 3 phần tử: 'DH0901', 'DH0902', 'DH0903' -->

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 |DH0901|không khớp mã, tăng check lên 1 và tăng i lên 1 |
| 2 | 1 | 1 |DH0902|gặp status đã hủy nên chạy lệnh continue nhảy thẳng vào vòng lặp và bỏ qua checked+=1 và i+=1 |
| 3 | 1 | 1 |DH0902|trực tiếp continue, không đổi i và checked |

Vì sao vòng lặp không dừng:
<!-- biến i luôn bẳng 1, điều kiện 1<2 luôn đúng vòng lặp bị dừng tại đơn DH0902 và không bao giờ tiến tới điều kiện dừng  -->

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
<!-- Dòng lệnh continue nằm trong khối if order[i]['status]='đã hủy' đã làm vòng lặp nhảy sang lượt mới ngay lập tức và bỏ qua toàn bộ các câu lệnh phía sau -->
<!-- Cách viết lại -->
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1

## 4. Đơn đã hủy có được cộng vào checked không
<!-- Trong mã nguồn hiện tại, đơn đã hủy không được cộng vào biến checked vì lệnh continue nằm ở phía trên dòng checked += 1 -->

## 5. Tra mã DH0902 phải trả về gì
<!-- Theo yêu cầu của hệ thống, đơn hàng có trạng thái "Đã hủy" được coi như không tồn tại vì vậy hàm phải bỏ qua đơn ở vị trí 1, tiếp tục xét nốt đơn cuối cùng rồi mới kết luận không tìm thấy sau khi đã xét qua cả 3 đơn -->

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
<!-- Trường hợp tốt nhất: Xét 1 đơn xảy ra khi đơn hàng cần tìm nằm ngay ở vị trí đầu tiên và không ở trạng thái đã hủy -->
<!-- Trường hợp xấu nhất: Xét toàn bộ n đơn xảy ra khi đơn càn nằm ở vị trí cuối, mã đơn không có danh sách , mã đơn có trong danh sách nhưng nằm ở trạng thái đã hủy nên vẫn phải duyệt hết danh sách -->

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có |orders = [{"code": "DH01", "status": "Đã hủy"}, {"code": "DH02", "status": "Đang giao"}] |1,2 | |
| Mã không có |orders = [{"code": "DH01", "status": "Đã giao"}, {"code": "DH02", "status": "Đã hủy"}] |None, 2 | |
| Danh sách rỗng |orders = [], code = "DH01" |None, 0 | |
