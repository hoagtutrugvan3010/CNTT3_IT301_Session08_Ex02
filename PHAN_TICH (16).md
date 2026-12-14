# phân tích lỗi: danh sách phát zing mp3

## 1. danh sách sau từng lệnh add_last (mã hiện tại)

| sau lệnh | các node từ head | tail đang trỏ tới |
|---|---|---|
| `add_last("ZM001")` | ZM001 -> None | ZM001 |
| `add_last("ZM002")` | ZM001 -> ZM002 -> None | ZM001 |
| `add_last("ZM003")` | ZM001 -> ZM003 -> None | ZM001 |

## 2. vì sao ZM002 biến mất?

do tail vẫn trỏ tới ZM001 nên khi thêm ZM003, liên kết tới ZM002 bị ghi đè, ZM002 bị tách khỏi danh sách

## 3. dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

thêm `self.tail = node` ở nhánh else, ngay sau `self.tail.next = node`

## 4. head và tail của morning sau add_first("ZM010")

head trỏ tới ZM010, tail vẫn là None vì chưa được cập nhật

## 5. vì sao self.tail.next = node báo AttributeError?

vì tail đang là None nên không thể truy cập thuộc tính next

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

cần cập nhật tail trỏ tới node mới để head và tail cùng trỏ tới ZM010

## 7. vì sao số bài là 3? phương thức nào quên tăng size?

vì `add_first` quên tăng size nên cần thêm `self.size += 1`

## 8. sau khi sửa, hai thao tác còn là O(1) không? vì sao?

có, vì cả hai chỉ cập nhật một số con trỏ và biến size, không cần duyệt danh sách