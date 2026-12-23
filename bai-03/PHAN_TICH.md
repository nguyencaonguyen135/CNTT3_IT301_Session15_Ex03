# Phân tích lỗi: tra cước chuyến đi

## 1. Chạy tay kịch bản (mã hiện tại)

| Lệnh | Ô 6 | Ô 3 |
|---|---|---|
| Ban đầu | `[]` | `[]` |
| `put("CX0001", 125000)` | `[[CX0001, 125000]]` | `[]` |
| `put("CX0002", 48000)` | `[[CX0001, 125000]]` | `[]` |
| `put("CX0009", 0)` | `[[CX0001, 125000], [CX0009, 0]]` | `[]` |
| `put("CX0017", 230000)` | `[[CX0001, 125000], [CX0009, 0]]` | `[[CX0017, 230000]]` |
| `put("CX0028", 61000)` | `[[CX0001, 125000], [CX0009, 0]]` | `[[CX0017, 230000], [CX0028, 61000]]` |

## 2. Chạy tay get("CX0028") với mã hiện tại

`CX0028` có chỉ số ô 3. Mã cũ chỉ kiểm tra `bucket[0]`, tức cặp
`[CX0017, 230000]`. Vì mã đó không bằng `CX0028`, hàm không kiểm tra cặp
thứ hai `[CX0028, 61000]` và rơi xuống `return None`, dù chuyến có trong ô.

## 3. Chuyến nào tra được trong cùng một ô

Mã cũ chỉ có thể tra được cặp đầu tiên được thêm vào mỗi ô. Vì vậy `CX0017`
tra được còn `CX0028` không tra được; thứ tự thêm vào quyết định cặp nào nằm
ở đầu ô, chứ không phải chuyến nào quan trọng hơn. Cách sửa là duyệt lần lượt
các cặp trong ô cho đến khi tìm thấy mã.

## 4. Dòng làm default bị bỏ qua

Lệnh `return None` cuối hàm làm mất giá trị `default` truyền vào. Theo đặc tả,
nếu đã duyệt hết ô mà không thấy mã thì phải `return default`.

## 5. if fare: và chuyến 0 đồng

Sau khi `get` được sửa, `get("CX0009")` trả về `0`. Nhưng `if fare:` coi `0`
là sai nên `fare_message` vẫn báo không tìm thấy. Các giá trị falsy khác như
`None`, `""`, `False`, `[]` cũng không qua điều kiện này. Vì cước hợp lệ có
thể bằng 0, hàm cần kiểm tra rõ `fare is not None`.

## 6. Hai cách phân biệt 0 đồng với không có

Có thể dùng `get(code)` rồi kiểm tra `fare is None`; hoặc dùng
`get(code, -1)` rồi kiểm tra `fare != -1`. Cách thứ nhất phù hợp hơn vì `None`
là dấu hiệu không tìm thấy theo mặc định và không nhầm với cước âm như `-1`
(hoàn tiền). Sentinel `-1` chỉ an toàn nếu miền dữ liệu đảm bảo cước không bao
giờ bằng `-1`.

## 7. Chi phí duyệt cả ô

Với hàm băm rải đều, duyệt các phần tử trong một ô có chi phí trung bình hằng
số theo hệ số tải; không làm tra cứu chậm đáng kể khi hệ số tải thấp. Nếu hệ
số tải `α = 0,5`, độ dài ô trung bình là `0,5` cặp: một lần tra cứu không thành
công so sánh trung bình `0,5` cặp. Tra cứu thành công có số lần so sánh trung
bình khoảng `1 + α/2 = 1,25` cặp với chaining và thứ tự chèn ngẫu nhiên. Trường
hợp xấu nhất vẫn là `O(n)` nếu nhiều mã rơi vào cùng ô.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Ô có một chuyến: thêm `("CX0017", 230000)`; tra `CX0017` | `230000` | `230000` |
| Va chạm: thêm `("CX0017", 230000)`, `("CX0028", 61000)`, `("CX0039", 39000)`; tra chuyến thứ hai và thứ ba | `61000`, `39000` | `61000`, `39000` |
| Chuyến miễn phí: thêm `("CX0009", 0)`; tra giá và gọi `fare_message` | `0`; `Chuyến CX0009: 0đ` | `0`; `Chuyến CX0009: 0đ` |
| Mã không có trong sổ đã có chuyến: tra `CX0099` không truyền default và truyền `-1` | `None`; `-1` | `None`; `-1` |
| Bảng rỗng: tra `CX0001` không truyền default và truyền `"trống"` | `None`; `"trống"` | `None`; `"trống"` |
