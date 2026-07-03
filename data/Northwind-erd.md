# SƠ ĐỒ MỐI QUAN HỆ TOÀN CẢNH (ENTITY RELATIONSHIP DIAGRAM)

Dưới đây là kiến trúc luồng dữ liệu của hệ thống Northwind. Dữ liệu được chia làm 3 phân hệ chính: **Khách hàng & Đơn hàng (Bán hàng)**, **Sản phẩm & Danh mục (Kho hàng)**, và **Nhà cung cấp (Chuỗi cung ứng)**.

```text
       [Suppliers] (Nhà cung cấp)
            │ (1)
            │
            ▼ (N)
       [Products] (Sản phẩm) ◄───────── [Categories] (Danh mục)
            │ (1)                           (1)
            │
            ▼ (N)
    [Order Details] (Chi tiết đơn hàng)
            ▲ (N)
            │
            │ (1)
        [Orders] (Đơn hàng) ◄────────── [Customers] (Khách hàng)
            │ (N)                           (1)
            │
            ▼ (1)
       [Employees] (Nhân viên)

```

---

# CHI TIẾT CẤU TRÚC BẢNG VÀ TỪ ĐIỂN DỮ LIỆU (DATA DICTIONARY)

Để phục vụ cho việc viết câu lệnh `JOIN` chính xác, em cần nắm rõ **Khóa chính (Primary Key - PK)** và **Khóa ngoại (Foreign Key - FK)** của từng bảng.

### 1. Phân hệ Bán hàng (Sales & Orders)

#### Bảng `Customers` (Thông tin Khách hàng)

* **Mô tả:** Lưu trữ thông tin đối tác mua hàng.
* **Cấu trúc Lõi:**
* `CustomerID` (**PK** - Kiểu Chuỗi): Mã định danh duy nhất của khách hàng.
* `CompanyName` (Chuỗi): Tên công ty/khách hàng.
* `ContactName` (Chuỗi): Tên người đại diện liên hệ.
* `Country` (Chuỗi): Quốc gia (Dùng để phân tích địa lý/thị trường).



#### Bảng `Orders` (Thông tin Đơn hàng Tổng quát)

* **Mô tả:** Ghi nhận thông tin phần "vỏ" của đơn hàng (Ai mua, ai bán, mua khi nào).
* **Cấu trúc Lõi:**
* `OrderID` (**PK** - Kiểu Số): Mã số hóa đơn duy nhất.
* `CustomerID` (**FK** liên kết với bảng `Customers`): Khách hàng nào mua?
* `EmployeeID` (**FK** liên kết với bảng `Employees`): Nhân viên nào bán?
* `OrderDate` (Datetime): Ngày đặt hàng (Trọng tâm để phân tích doanh thu theo thời gian).
* `Freight` (Số thực): Chi phí vận chuyển.



#### Bảng `OrderDetails` (Chi tiết Đơn hàng)

* **Mô tả:** Đây là bảng chứa dữ liệu "lõi" để tính doanh thu. Một Đơn hàng (`OrderID`) có thể mua nhiều Sản phẩm khác nhau, mỗi sản phẩm sẽ nằm trên 1 dòng trong bảng này.
* **Cấu trúc Lõi:**
* `OrderID` (**PK, FK**): Mã đơn hàng.
* `ProductID` (**PK, FK** liên kết với bảng `Products`): Mã sản phẩm được mua.
* `UnitPrice` (Số thực): Giá bán thực tế tại thời điểm mua (Có thể khác giá niêm yết).
* `Quantity` (Số nguyên): Số lượng mua.
* `Discount` (Số thực): Tỷ lệ giảm giá (Ví dụ: 0.15 tương đương giảm 15%).
* *💡 Công thức tính doanh thu thực tế của 1 dòng:* `UnitPrice * Quantity * (1 - Discount)`



---

### 2. Phân hệ Sản phẩm & Kho hàng (Products & Inventory)

#### Bảng `Products` (Thông tin Sản phẩm)

* **Mô tả:** Lưu trữ danh mục sản phẩm doanh nghiệp đang kinh doanh.
* **Cấu trúc Lõi:**
* `ProductID` (**PK** - Kiểu Số): Mã sản phẩm.
* `ProductName` (Chuỗi): Tên sản phẩm.
* `SupplierID` (**FK** liên kết với bảng `Suppliers`): Do nhà cung cấp nào cung ứng?
* `CategoryID` (**FK** liên kết với bảng `Categories`): Thuộc danh mục hàng hóa nào?
* `UnitPrice` (Số thực): Giá bán niêm yết hiện tại.
* `UnitsInStock` (Số nguyên): Số lượng hàng còn tồn kho (Dùng cho bài toán dự báo tồn kho).



#### Bảng `Categories` (Danh mục Sản phẩm)

* **Mô tả:** Phân loại sản phẩm (Ví dụ: Đồ uống, Hải sản, Thực phẩm đóng hộp).
* **Cấu trúc Lõi:**
* `CategoryID` (**PK**): Mã danh mục.
* `CategoryName` (Chuỗi): Tên nhóm hàng.
* `Description` (Chuỗi): Mô tả chi tiết về nhóm hàng.



---

### 3. Phân hệ Nhân sự & Đối tác (Human Resources & Partners)

#### Bảng `Employees` (Thông tin Nhân viên)

* **Mô tả:** Lưu trữ danh sách nhân viên sales.
* **Cấu trúc Lõi:**
* `EmployeeID` (**PK**): Mã nhân viên.
* `LastName` / `FirstName` (Chuỗi): Họ và Tên.
* `ReportsTo` (**FK** liên kết ngược lại với bảng `Employees`): Mã của người quản lý trực tiếp (Kiến trúc đệ quy tự tham chiếu - Self Join).



#### Bảng `Suppliers` (Thông tin Nhà cung cấp)

* **Mô tả:** Nguồn cung ứng hàng hóa đầu vào.
* **Cấu trúc Lõi:**
* `SupplierID` (**PK**): Mã nhà cung cấp.
* `CompanyName` (Chuỗi): Tên công ty cung cấp hàng.