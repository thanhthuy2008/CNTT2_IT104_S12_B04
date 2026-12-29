# Thiết kế CSS -- Phần 3

## 1. Phạm vi thực hiện

Viết năm quy tắc CSS gốc cho phần nội dung chính và khu vực sản phẩm.
Các quy tắc phải đặt **ngoài mọi khối `@media`** để áp dụng ở mọi kích
thước màn hình.

Trong mỗi quy tắc, sắp xếp thuộc tính theo thứ tự: 1. Bố cục: `display`,
`flex`, `flex-wrap`, `gap` (nếu có). 2. Hộp: `padding`, `border`,
`border-radius`. 3. Chữ: `font-weight`, `text-align`, `text-decoration`
(nếu có). 4. Màu: `color`, `background-color`.

## 2. Năm quy tắc cần viết

### 2.1. Nội dung chính -- `main`

-   Đệm: `16px`.

### 2.2. Filter Panel -- `.filter-panel`

-   Ẩn bộ lọc ở bố cục điện thoại: `display: none`.
-   Đệm: `16px`.
-   Viền: `1px solid #d6dce5`.
-   Bo góc: `12px`.
-   Nền: `#ffffff`.

### 2.3. Product Grid -- `.product-grid`

-   Dùng Flexbox: `display: flex`.
-   Cho phép các thẻ sản phẩm xuống dòng: `flex-wrap: wrap`.
-   Khoảng cách giữa các thẻ: `gap: 16px`.

### 2.4. Product Card -- `.product-card`

-   Hệ số co giãn: `flex: 1 1 100%`.
-   Đệm: `12px`.
-   Viền: `1px solid #d6dce5`.
-   Bo góc: `12px`.
-   Nền: `#ffffff`.
-   Không đặt chiều rộng cố định; để Flexbox phân chia không gian theo
    dòng.

### 2.5. Add Link -- `.add-link`

-   Hiển thị dạng khối để vùng bấm có đủ chiều cao: `display: block`.
-   Đệm: `10px 16px`.
-   Bo góc: `8px`.
-   Chữ đậm: `font-weight: 700`.
-   Căn giữa: `text-align: center`.
-   Bỏ gạch chân: `text-decoration: none`.
-   Màu chữ: `#ffffff`.
-   Màu nền xanh điện: `#1d4ed8`.

## 3. Lưu ý khi viết CSS

-   Đặt cả năm quy tắc ở ngoài mọi khối `@media`.
-   Không thêm `width` hoặc `position` nếu đề không yêu cầu.
-   Giữ đúng thứ tự thuộc tính: bố cục → hộp → chữ → màu.
-   Trong HTML hiện tại, phần nội dung chính là thẻ `<main>` không có
    class. Vì vậy selector phù hợp là `main`, không phải `.main`. Dấu
    chấm chỉ dùng khi phần tử có class tên `main`.
-   Các thông số trên được tổng hợp từ yêu cầu trong ảnh và những tiêu
    chí kiểm tra đã xuất hiện trong quá trình làm bài; đây là bản nội
    dung dựng lại, không phải bản trích từ một file `thiet_ke.md` gốc.
