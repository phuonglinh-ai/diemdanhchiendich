# Cổng Chiến dịch

Cổng truy cập các link chiến dịch (*Campaign Hub*): trang web tĩnh để **tìm và mở đúng link chiến dịch** chỉ với một chạm.
Chỉ có một file `index.html` — không cần cài đặt, không thư viện, không máy chủ riêng, chạy tốt trên điện thoại và máy tính.

Danh sách chiến dịch đọc từ **file CSV** nên thay đổi dữ liệu không phải sửa mã nguồn.

---

## Mục lục

- [Tính năng](#tính-năng)
- [Bắt đầu nhanh](#bắt-đầu-nhanh)
- [Định dạng file CSV](#định-dạng-file-csv)
- [Triển khai lên web](#triển-khai-lên-web)
- [Tên tỉnh (`province-name`)](#tên-tỉnh-province-name)
- [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)
- [Quyền riêng tư](#quyền-riêng-tư)
- [Trình duyệt hỗ trợ](#trình-duyệt-hỗ-trợ)
- [Câu hỏi thường gặp](#câu-hỏi-thường-gặp)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)

## Tính năng

- 📋 **Hiện toàn bộ danh sách chiến dịch** dạng thẻ — nhìn và chạm, không phải mò trong dropdown dài.
- 🔍 **Tìm kiếm thông minh**: không cần gõ dấu, không phân biệt hoa/thường, gõ liền cũng được
  (`that khe`, `THATKHE` đều ra *Thất Khê*); gõ nhiều từ thì lọc theo đủ các từ; phần khớp được tô đậm.
- ✅ **Chống bấm nhầm**: chạm để *chọn* chiến dịch, thanh dưới cùng hiện tên chiến dịch, bấm **TRUY CẬP** mới mở link.
- ⭐ **Nhớ "Truy cập gần nhất"**: lần sau mở trang, chiến dịch đã truy cập lần trước nằm sẵn trên cùng — một chạm là xong.
- 🕘 **Đánh dấu đã truy cập hôm nay** (✓ kèm giờ) trên thiết bị đang dùng.
- 🏷️ **Lọc theo nhóm** (Xã / Phường / Đảng ủy…) nếu file CSV có cột Nhóm.
- 🔗 **Chia sẻ / sao chép link**: điện thoại mở bảng chia sẻ (Zalo, Messenger…), máy tính sao chép vào bộ nhớ tạm.
- ⌨️ **Phím tắt** trên máy tính: `/` `↑` `↓` `Enter` `Esc`, nhấp đúp để truy cập.
- 🌗 Tự theo **chế độ sáng/tối** của thiết bị; giao diện co giãn theo màn hình.
- 🗂️ **Dùng cho nhiều tỉnh**: mỗi tỉnh một thư mục, tên tỉnh đặt trong biến `province-name`.

## Bắt đầu nhanh

1. Tải về `index.html`.
2. Soạn file `danh-sach.csv` (xem [định dạng](#định-dạng-file-csv)) và lưu dạng **CSV UTF-8**.
3. Đặt hai file **cùng một thư mục** trên máy chủ web → mở `index.html`.

Xem thử ngay trên máy (không cần máy chủ): nhấp đúp `index.html` → bấm **Chọn file CSV** (hoặc kéo-thả file vào trang).

Repository có sẵn `danh-sach.csv` **mẫu**: 20 chiến dịch giả lập, link giả `example.com`, có cột Nhóm —
mở trang là xem thử được ngay. Dùng thật thì thay bằng danh sách thật.

Hoặc chạy máy chủ thử cục bộ:

```bash
cd diem-danh
python3 -m http.server 8000
# mở http://localhost:8000
```

## Định dạng file CSV

Mỗi dòng một chiến dịch. Dòng tiêu đề **không bắt buộc**.

| Cột | Nội dung | Bắt buộc |
|:---:|---|:---:|
| 1 | Tên chiến dịch (hiện trên trang và dùng để tìm kiếm) | ✔ |
| 2 | Link chiến dịch, bắt đầu bằng `http://` hoặc `https://` | ✔ |
| 3 | Nhóm — có cột này thì trang hiện các nút lọc theo nhóm | |

Ví dụ:

```csv
Tên,Link,Nhóm
Thất Khê,https://example.com/chien-dich/thatkhe,Xã
Đông Kinh,https://example.com/chien-dich/dongkinh,Phường
"Đảng ủy MTTQ, các đoàn thể tỉnh",https://example.com/chien-dich/dumttq,Đảng ủy tỉnh
```

Quy tắc:

- **Mã hóa UTF-8** (có hoặc không có BOM). Excel: *Lưu thành → CSV UTF-8 (Comma delimited)*.
- Dấu phân cách `,` `;` `|` hoặc Tab — trang tự nhận.
- Tên có dấu phẩy phải đặt trong ngoặc kép `"..."`.
- Nếu có dòng tiêu đề, trang tìm cột theo tên: cột bắt đầu bằng **Tên**; cột **Link** / **Liên kết** /
  **Đường dẫn** / **URL**; cột **Nhóm**. Thứ tự cột khi đó không quan trọng, cột thừa bị bỏ qua.
- Dòng thiếu tên hoặc link không hợp lệ bị bỏ qua; cuối trang báo số dòng bị bỏ (kèm số dòng trong file).
- Thứ tự hiển thị = thứ tự trong file.

## Triển khai lên web

Trang là file tĩnh nên đặt được ở bất kỳ đâu phục vụ file HTML: máy chủ web của cơ quan, hosting, hoặc **GitHub Pages**.

### GitHub Pages

1. Đẩy repository lên GitHub (`index.html`, `danh-sach.csv`, `README.md`).
2. **Settings → Pages → Build and deployment**: chọn *Deploy from a branch*, chọn nhánh (VD `main`) và thư mục gốc (`/ (root)`).
3. Sau ít phút, trang chạy tại `https://<tài-khoản>.github.io/<repository>/` — hiện tiêu đề mặc định "Cổng Chiến dịch".

> [!NOTE]
> Repository công khai thì ai cũng xem được `danh-sach.csv`. Danh sách link chiến dịch vốn là link công khai,
> nhưng đừng đưa thông tin nội bộ khác vào file.

### Máy chủ web của cơ quan / hosting

Chép `index.html` và `danh-sach.csv` vào cùng một thư mục trên máy chủ, rồi điền
[tên tỉnh](#tên-tỉnh-province-name) vào `index.html`. Nhiều tỉnh trên cùng một hosting thì mỗi tỉnh một thư mục:

```text
quang-tri/
├── index.html      # province-name = "Quảng Trị"
└── danh-sach.csv   # danh sách chiến dịch của Quảng Trị
thanh-hoa/
├── index.html      # province-name = "Thanh Hóa"
└── danh-sach.csv
```

### Cập nhật danh sách

Chỉ cần thay file CSV. Trang luôn tải lại CSV mới (không dùng bản lưu tạm), không phải sửa `index.html`.

## Tên tỉnh (`province-name`)

Tiêu đề trang = **Cổng Chiến dịch** + tên tỉnh. Tên tỉnh điền ở **đầu file** `index.html`, ngay dưới thẻ `<title>`:

```html
<meta name="province-name" content="Quảng Trị">
```

| Giá trị `content` | Tiêu đề lớn và tên tab |
|---|---|
| `Quảng Trị` | Cổng Chiến dịch Quảng Trị |
| `tỉnh Quảng Trị` | Cổng Chiến dịch tỉnh Quảng Trị |
| để trống (hoặc xóa dòng này) | Cổng Chiến dịch |

Trang không nhận tham số nào trên địa chỉ: luôn đọc file `danh-sach.csv` cùng thư mục.

## Hướng dẫn sử dụng

**Điện thoại**

1. Gõ vài chữ tên chiến dịch vào ô tìm kiếm (có dấu hoặc không dấu) — hoặc cuộn danh sách.
2. Chạm vào chiến dịch → thanh dưới cùng hiện tên chiến dịch đã chọn.
3. Bấm **TRUY CẬP** → trang chiến dịch mở ở tab mới.
4. Lần sau: bấm **TRUY CẬP NGAY** ở ô *Truy cập gần nhất* trên cùng.

**Máy tính — phím tắt**

| Phím | Tác dụng |
|---|---|
| `/` | Nhảy vào ô tìm kiếm |
| `↑` `↓` | Chọn chiến dịch trước/sau trong kết quả |
| `Enter` | Lần 1: chọn kết quả đầu tiên · Lần 2: truy cập |
| `Esc` | Xóa ô tìm kiếm |
| Nhấp đúp | Truy cập luôn chiến dịch đó |

## Quyền riêng tư

- Trang **không gửi dữ liệu đi đâu**: không biểu mẫu, không thống kê, không cookie, không gọi dịch vụ bên ngoài.
- "Truy cập" chỉ là **mở link chiến dịch** trong tab mới (`rel="noopener noreferrer"`).
  Hệ thống chiến dịch ghi nhận như một lượt mở link bình thường.
- Lịch sử truy cập chỉ lưu trong trình duyệt của thiết bị (`localStorage`),
  người khác không xem được; xóa dữ liệu trình duyệt là mất. Bấm **Bỏ ghi nhớ** để xóa mục *Truy cập gần nhất*.

## Trình duyệt hỗ trợ

Chrome, Edge, Firefox, Safari bản mới (máy tính và điện thoại). Không hỗ trợ Internet Explorer.

## Câu hỏi thường gặp

<details>
<summary><b>Mở trang thấy "Chưa tải được danh sách chiến dịch"?</b></summary>

File `danh-sach.csv` không nằm cùng thư mục với `index.html`, hoặc sai tên file.
Kiểm tra tên file (phân biệt hoa/thường trên nhiều máy chủ) và đường dẫn.
</details>

<details>
<summary><b>Nhấp đúp mở file trên máy thì trang đòi chọn file CSV?</b></summary>

Đúng như thiết kế: khi mở bằng `file://`, trình duyệt không cho trang tự đọc file bên cạnh.
Chọn hoặc kéo-thả file CSV vào trang, hoặc chạy máy chủ thử (`python3 -m http.server`).
</details>

<details>
<summary><b>Báo "File không phải UTF-8"?</b></summary>

Lưu lại file bằng Excel: <i>File → Lưu thành → CSV UTF-8 (Comma delimited)</i>.
</details>

<details>
<summary><b>Một số chiến dịch không hiện?</b></summary>

Xem dòng cảnh báo cuối trang: dòng thiếu tên hoặc link không bắt đầu bằng <code>http://</code>/<code>https://</code> bị bỏ qua.
</details>

<details>
<summary><b>Đổi màu, chữ trên trang?</b></summary>

Tên tỉnh trong tiêu đề đổi qua biến <a href="#tên-tỉnh-province-name"><code>province-name</code></a>.
Màu sắc nằm trong các biến CSS ở đầu thẻ <code>&lt;style&gt;</code> của <code>index.html</code>
(<code>--primary</code>, <code>--hero</code>…), có bộ riêng cho chế độ tối.
</details>

## Cấu trúc thư mục

```text
diem-danh/
├── index.html      # toàn bộ trang: HTML + CSS + JavaScript
├── danh-sach.csv   # danh sách chiến dịch (bản mẫu: 20 chiến dịch giả, link example.com)
└── README.md
```
