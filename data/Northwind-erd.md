# TÀI LIỆU MÔ TẢ CƠ SỞ DỮ LIỆU NORTHWIND

> Nguồn: Script DDL SQL Server (`USE [Northwind]`) — tài liệu này hệ thống hóa lại toàn bộ 13 bảng, khóa chính/khóa ngoại, ràng buộc và mối quan hệ nghiệp vụ giữa các bảng.

---

## 1. Tổng quan

Northwind là cơ sở dữ liệu mẫu mô phỏng hoạt động kinh doanh của một công ty **thương mại (nhập khẩu/phân phối thực phẩm)**, bao gồm các nghiệp vụ chính:

- Quản lý **khách hàng** và **phân loại khách hàng** (demographics).
- Quản lý **nhân viên** (cấu trúc báo cáo cấp trên/cấp dưới, khu vực phụ trách).
- Quản lý **nhà cung cấp** và **sản phẩm** theo **danh mục**.
- Quản lý **đơn hàng**, **chi tiết đơn hàng** và **đơn vị vận chuyển**.
- Quản lý **khu vực địa lý** (Region → Territories) và phân công nhân viên theo khu vực.

Toàn bộ 13 bảng thuộc schema `dbo`, dùng engine SQL Server, khóa chính chủ yếu là `IDENTITY` (auto-increment) hoặc khóa tự nhiên dạng mã (`nchar`).

---

## 2. Sơ đồ mối quan hệ (ERD dạng văn bản)

```
Categories ─────────┐
                     │ (1-n)
Suppliers ───────────┼──> Products ──> Order Details <── Orders
                     │                                      │
                     │                                      ├──> Customers
                     │                                      ├──> Employees ──> Employees (self: ReportsTo)
                     │                                      └──> Shippers
                     │
CustomerDemographics ──(n-n via CustomerCustomerDemo)── Customers

Region ──> Territories <──(n-n via EmployeeTerritories)──> Employees
```

**Sơ đồ Mermaid (dán vào công cụ hỗ trợ Mermaid để xem trực quan):**

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : "phân loại"
    SUPPLIERS ||--o{ PRODUCTS : "cung cấp"
    PRODUCTS ||--o{ ORDER_DETAILS : "được đặt trong"
    ORDERS ||--o{ ORDER_DETAILS : "gồm các dòng"
    CUSTOMERS ||--o{ ORDERS : "đặt"
    EMPLOYEES ||--o{ ORDERS : "phụ trách"
    SHIPPERS ||--o{ ORDERS : "vận chuyển"
    EMPLOYEES ||--o{ EMPLOYEES : "báo cáo cho (ReportsTo)"
    CUSTOMERS ||--o{ CUSTOMER_CUSTOMER_DEMO : "thuộc nhóm"
    CUSTOMER_DEMOGRAPHICS ||--o{ CUSTOMER_CUSTOMER_DEMO : "phân loại"
    EMPLOYEES ||--o{ EMPLOYEE_TERRITORIES : "phụ trách khu vực"
    TERRITORIES ||--o{ EMPLOYEE_TERRITORIES : "được phụ trách bởi"
    REGION ||--o{ TERRITORIES : "chứa"
```

---

## 3. Chi tiết từng bảng

### 3.1. `Categories` — Danh mục sản phẩm

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| CategoryID | int | PK, IDENTITY(1,1) | Khóa chính tự tăng |
| CategoryName | nvarchar(15) | NOT NULL | Tên danh mục |
| Description | ntext | NULL | Mô tả danh mục |
| Picture | image | NULL | Ảnh minh họa (kiểu dữ liệu nhị phân cũ) |

**Khóa chính:** `PK_Categories (CategoryID)`
**Quan hệ:** 1 Category → N Products.

---

### 3.2. `Suppliers` — Nhà cung cấp

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| SupplierID | int | PK, IDENTITY(1,1) | Khóa chính tự tăng |
| CompanyName | nvarchar(40) | NOT NULL | Tên công ty |
| ContactName | nvarchar(30) | NULL | Người liên hệ |
| ContactTitle | nvarchar(30) | NULL | Chức danh người liên hệ |
| Address | nvarchar(60) | NULL | Địa chỉ |
| City | nvarchar(15) | NULL | Thành phố |
| Region | nvarchar(15) | NULL | Vùng (chuỗi tự do, khác bảng `Region`) |
| PostalCode | nvarchar(10) | NULL | Mã bưu điện |
| Country | nvarchar(15) | NULL | Quốc gia |
| Phone | nvarchar(24) | NULL | Điện thoại |
| Fax | nvarchar(24) | NULL | Fax |
| HomePage | ntext | NULL | Trang web |

**Khóa chính:** `PK_Suppliers (SupplierID)`
**Quan hệ:** 1 Supplier → N Products.

> ⚠️ Lưu ý: cột `Region` ở đây là text tự do (tên vùng miền địa chỉ), **không phải khóa ngoại** tới bảng `Region` (bảng `Region` chỉ liên kết với `Territories`).

---

### 3.3. `Products` — Sản phẩm

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| ProductID | int | PK, IDENTITY(1,1) | Khóa chính tự tăng |
| ProductName | nvarchar(40) | NOT NULL | Tên sản phẩm |
| SupplierID | int | NULL, FK → Suppliers | Nhà cung cấp |
| CategoryID | int | NULL, FK → Categories | Danh mục |
| QuantityPerUnit | nvarchar(20) | NULL | Quy cách đóng gói |
| UnitPrice | money | NULL, DEFAULT 0 | Đơn giá |
| UnitsInStock | smallint | NULL, DEFAULT 0 | Tồn kho |
| UnitsOnOrder | smallint | NULL, DEFAULT 0 | Số lượng đang đặt hàng bổ sung |
| ReorderLevel | smallint | NULL, DEFAULT 0 | Ngưỡng đặt hàng lại |
| Discontinued | bit | NOT NULL, DEFAULT 0 | Đã ngừng kinh doanh? |

**Khóa chính:** `PK_Products (ProductID)`
**Khóa ngoại:**
- `FK_Products_Categories`: CategoryID → Categories.CategoryID
- `FK_Products_Suppliers`: SupplierID → Suppliers.SupplierID

**Ràng buộc CHECK:**
- `CK_Products_UnitPrice`: UnitPrice >= 0
- `CK_ReorderLevel`: ReorderLevel >= 0
- `CK_UnitsInStock`: UnitsInStock >= 0
- `CK_UnitsOnOrder`: UnitsOnOrder >= 0

---

### 3.4. `Customers` — Khách hàng

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| CustomerID | nchar(5) | PK | Mã khách hàng dạng chữ, độ dài cố định |
| CompanyName | nvarchar(40) | NOT NULL | Tên công ty khách hàng |
| ContactName | nvarchar(30) | NULL | Người liên hệ |
| ContactTitle | nvarchar(30) | NULL | Chức danh |
| Address | nvarchar(60) | NULL | Địa chỉ |
| City | nvarchar(15) | NULL | Thành phố |
| Region | nvarchar(15) | NULL | Vùng (text tự do) |
| PostalCode | nvarchar(10) | NULL | Mã bưu điện |
| Country | nvarchar(15) | NULL | Quốc gia |
| Phone | nvarchar(24) | NULL | Điện thoại |
| Fax | nvarchar(24) | NULL | Fax |

**Khóa chính:** `PK_Customers (CustomerID)`
**Quan hệ:** 1 Customer → N Orders; N Customers ↔ N CustomerDemographics (qua bảng trung gian `CustomerCustomerDemo`).

---

### 3.5. `CustomerDemographics` — Phân loại khách hàng

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| CustomerTypeID | nchar(10) | PK | Mã loại khách hàng |
| CustomerDesc | ntext | NULL | Mô tả loại khách hàng |

**Khóa chính:** `PK_CustomerDemographics (CustomerTypeID)`

---

### 3.6. `CustomerCustomerDemo` — Bảng trung gian Khách hàng ↔ Phân loại

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| CustomerID | nchar(5) | PK, FK → Customers | |
| CustomerTypeID | nchar(10) | PK, FK → CustomerDemographics | |

**Khóa chính:** `PK_CustomerCustomerDemo (CustomerID, CustomerTypeID)` — khóa phức hợp.
**Khóa ngoại:**
- `FK_CustomerCustomerDemo_Customers`: CustomerID → Customers.CustomerID
- `FK_CustomerCustomerDemo`: CustomerTypeID → CustomerDemographics.CustomerTypeID

> Đây là bảng giải quyết quan hệ **nhiều-nhiều (N-N)** giữa Customers và CustomerDemographics — một khách hàng có thể thuộc nhiều nhóm phân loại, và một nhóm phân loại có thể có nhiều khách hàng.

---

### 3.7. `Employees` — Nhân viên

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| EmployeeID | int | PK, IDENTITY(1,1) | Khóa chính tự tăng |
| LastName | nvarchar(20) | NOT NULL | Họ |
| FirstName | nvarchar(10) | NOT NULL | Tên |
| Title | nvarchar(30) | NULL | Chức danh công việc |
| TitleOfCourtesy | nvarchar(25) | NULL | Danh xưng (Mr./Ms....) |
| BirthDate | datetime | NULL, CHECK < GETDATE() | Ngày sinh |
| HireDate | datetime | NULL | Ngày vào làm |
| Address | nvarchar(60) | NULL | Địa chỉ |
| City | nvarchar(15) | NULL | Thành phố |
| Region | nvarchar(15) | NULL | Vùng (text tự do) |
| PostalCode | nvarchar(10) | NULL | Mã bưu điện |
| Country | nvarchar(15) | NULL | Quốc gia |
| HomePhone | nvarchar(24) | NULL | Điện thoại nhà |
| Extension | nvarchar(4) | NULL | Số máy lẻ |
| Photo | image | NULL | Ảnh đại diện |
| Notes | ntext | NULL | Ghi chú |
| ReportsTo | int | NULL, FK → Employees | Quản lý trực tiếp (self-reference) |
| PhotoPath | nvarchar(255) | NULL | Đường dẫn ảnh |

**Khóa chính:** `PK_Employees (EmployeeID)`
**Khóa ngoại:** `FK_Employees_Employees`: ReportsTo → Employees.EmployeeID *(quan hệ đệ quy — mô hình cây tổ chức nhân sự)*
**Ràng buộc CHECK:** `CK_Birthdate`: BirthDate < GETDATE()

> 💡 Đây là ví dụ kinh điển về **self-referencing foreign key**: mỗi nhân viên có thể có một `ReportsTo` trỏ về `EmployeeID` của một nhân viên khác — dùng để dựng sơ đồ tổ chức (org chart) bằng truy vấn đệ quy (`CONNECT BY` trong Oracle hoặc CTE đệ quy trong SQL Server).

---

### 3.8. `EmployeeTerritories` — Bảng trung gian Nhân viên ↔ Khu vực

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| EmployeeID | int | PK, FK → Employees | |
| TerritoryID | nvarchar(20) | PK, FK → Territories | |

**Khóa chính:** `PK_EmployeeTerritories (EmployeeID, TerritoryID)` — khóa phức hợp.
**Khóa ngoại:**
- `FK_EmployeeTerritories_Employees`: EmployeeID → Employees.EmployeeID
- `FK_EmployeeTerritories_Territories`: TerritoryID → Territories.TerritoryID

> Giải quyết quan hệ **N-N** giữa Employees và Territories — một nhân viên có thể phụ trách nhiều khu vực, một khu vực có thể có nhiều nhân viên phụ trách.

---

### 3.9. `Region` — Vùng miền

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| RegionID | int | PK | Mã vùng |
| RegionDescription | nchar(50) | NOT NULL | Tên/mô tả vùng |

**Khóa chính:** `PK_Region (RegionID)`
**Quan hệ:** 1 Region → N Territories.

---

### 3.10. `Territories` — Khu vực

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| TerritoryID | nvarchar(20) | PK | Mã khu vực |
| TerritoryDescription | nchar(50) | NOT NULL | Tên khu vực |
| RegionID | int | NOT NULL, FK → Region | Vùng chứa khu vực này |

**Khóa chính:** `PK_Territories (TerritoryID)`
**Khóa ngoại:** `FK_Territories_Region`: RegionID → Region.RegionID

---

### 3.11. `Shippers` — Đơn vị vận chuyển

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| ShipperID | int | PK, IDENTITY(1,1) | Khóa chính tự tăng |
| CompanyName | nvarchar(40) | NOT NULL | Tên đơn vị vận chuyển |
| Phone | nvarchar(24) | NULL | Điện thoại |

**Khóa chính:** `PK_Shippers (ShipperID)`
**Quan hệ:** 1 Shipper → N Orders.

---

### 3.12. `Orders` — Đơn hàng

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| OrderID | int | PK, IDENTITY(1,1) | Khóa chính tự tăng |
| CustomerID | nchar(5) | NULL, FK → Customers | Khách hàng đặt hàng |
| EmployeeID | int | NULL, FK → Employees | Nhân viên phụ trách |
| OrderDate | datetime | NULL | Ngày đặt hàng |
| RequiredDate | datetime | NULL | Ngày yêu cầu giao |
| ShippedDate | datetime | NULL | Ngày giao thực tế |
| ShipVia | int | NULL, FK → Shippers | Đơn vị vận chuyển |
| Freight | money | NULL, DEFAULT 0 | Phí vận chuyển |
| ShipName | nvarchar(40) | NULL | Tên người nhận |
| ShipAddress | nvarchar(60) | NULL | Địa chỉ giao hàng |
| ShipCity | nvarchar(15) | NULL | Thành phố giao hàng |
| ShipRegion | nvarchar(15) | NULL | Vùng giao hàng |
| ShipPostalCode | nvarchar(10) | NULL | Mã bưu điện giao hàng |
| ShipCountry | nvarchar(15) | NULL | Quốc gia giao hàng |

**Khóa chính:** `PK_Orders (OrderID)`
**Khóa ngoại:**
- `FK_Orders_Customers`: CustomerID → Customers.CustomerID
- `FK_Orders_Employees`: EmployeeID → Employees.EmployeeID
- `FK_Orders_Shippers`: ShipVia → Shippers.ShipperID

> Lưu ý nghiệp vụ: 3 mốc thời gian `OrderDate / RequiredDate / ShippedDate` cho phép tính **độ trễ giao hàng** (`ShippedDate - RequiredDate`) — một chỉ số vận hành (fulfillment) thường gặp trong các bài toán phân tích chuỗi cung ứng.

---

### 3.13. `Order Details` — Chi tiết đơn hàng

| Cột | Kiểu dữ liệu | Ràng buộc | Ghi chú |
|---|---|---|---|
| OrderID | int | PK, FK → Orders | |
| ProductID | int | PK, FK → Products | |
| UnitPrice | money | NOT NULL, DEFAULT 0 | Đơn giá tại thời điểm đặt hàng (snapshot) |
| Quantity | smallint | NOT NULL, DEFAULT 1 | Số lượng |
| Discount | real | NOT NULL, DEFAULT 0 | Tỷ lệ giảm giá (0 → 1) |

**Khóa chính:** `PK_Order_Details (OrderID, ProductID)` — khóa phức hợp (bảng giao dịch chi tiết, cũng là bảng giải quyết N-N giữa Orders và Products).
**Khóa ngoại:**
- `FK_Order_Details_Orders`: OrderID → Orders.OrderID
- `FK_Order_Details_Products`: ProductID → Products.ProductID

**Ràng buộc CHECK:**
- `CK_Discount`: 0 <= Discount <= 1
- `CK_Quantity`: Quantity > 0
- `CK_UnitPrice`: UnitPrice >= 0

> ⚠️ Lưu ý quan trọng khi phân tích: `UnitPrice` trong `Order Details` là **giá chốt tại thời điểm bán**, có thể khác với `UnitPrice` hiện tại trong bảng `Products` (giá có thể đã thay đổi theo thời gian). Khi tính doanh thu, luôn dùng `UnitPrice` của `Order Details`, **không** join lấy giá từ `Products`.

---

## 4. Bảng tổng hợp khóa ngoại (Foreign Key Map)

| Bảng con | Cột FK | Bảng cha | Cột PK tham chiếu |
|---|---|---|---|
| CustomerCustomerDemo | CustomerID | Customers | CustomerID |
| CustomerCustomerDemo | CustomerTypeID | CustomerDemographics | CustomerTypeID |
| Employees | ReportsTo | Employees | EmployeeID *(self)* |
| EmployeeTerritories | EmployeeID | Employees | EmployeeID |
| EmployeeTerritories | TerritoryID | Territories | TerritoryID |
| Order Details | OrderID | Orders | OrderID |
| Order Details | ProductID | Products | ProductID |
| Orders | CustomerID | Customers | CustomerID |
| Orders | EmployeeID | Employees | EmployeeID |
| Orders | ShipVia | Shippers | ShipperID |
| Products | CategoryID | Categories | CategoryID |
| Products | SupplierID | Suppliers | SupplierID |
| Territories | RegionID | Region | RegionID |

---

## 5. Phân nhóm bảng theo miền nghiệp vụ (Domain Grouping)

| Nhóm | Các bảng | Vai trò |
|---|---|---|
| **Khách hàng** | Customers, CustomerDemographics, CustomerCustomerDemo | Thông tin khách hàng và phân loại |
| **Nhân sự & Địa bàn** | Employees, EmployeeTerritories, Territories, Region | Nhân viên, tổ chức, khu vực phụ trách |
| **Sản phẩm & Nguồn cung** | Products, Categories, Suppliers | Danh mục, sản phẩm, nhà cung cấp |
| **Giao dịch** | Orders, Order Details, Shippers | Đơn hàng, chi tiết đơn hàng, vận chuyển |

---

## 6. Các bảng có khóa chính phức hợp (Composite Key)

Đây là 3 bảng cần lưu ý đặc biệt khi viết JOIN, vì khóa chính gồm 2 cột thay vì 1 cột đơn:

1. `CustomerCustomerDemo` → PK (CustomerID, CustomerTypeID)
2. `EmployeeTerritories` → PK (EmployeeID, TerritoryID)
3. `Order Details` → PK (OrderID, ProductID)

> 🛑 **Bẫy thường gặp:** khi JOIN các bảng này chỉ theo 1 trong 2 cột khóa (ví dụ chỉ `ON ProductID` mà quên `OrderID`), kết quả sẽ bị **nhân bản dòng (fan-out)** — nguyên nhân phổ biến nhất gây sai lệch số liệu doanh thu khi phân tích `Order Details`.

---

## 7. Một số lưu ý kiểu dữ liệu đáng chú ý

- **`money`** (UnitPrice, Freight): kiểu tiền tệ riêng của SQL Server, có độ chính xác cố định 4 chữ số thập phân — khi đưa qua Pandas/Oracle cần ép về `NUMERIC`/`DECIMAL` tương ứng, tránh lỗi làm tròn.
- **`nchar` cố định độ dài** (CustomerID, CustomerTypeID, RegionDescription...): luôn bị đệm khoảng trắng cho đủ độ dài — cần `TRIM()`/`.str.strip()` trước khi so sánh hoặc gom nhóm.
- **`ntext` / `image`**: kiểu dữ liệu cũ (deprecated từ SQL Server 2005), dùng cho văn bản dài và dữ liệu nhị phân; các hệ thống hiện đại nên thay bằng `nvarchar(max)` / `varbinary(max)`.
- **`bit`** (Discontinued): kiểu boolean (0/1) của SQL Server.
- Bảng `Order Details` có tên chứa khoảng trắng (`[Order Details]`) — khi thao tác cần luôn đặt trong ngoặc vuông `[...]` (SQL Server) hoặc ngoặc kép `"..."` (chuẩn ANSI/Oracle).

---

## 8. Gợi ý các câu hỏi phân tích thường gặp trên schema này

- Doanh thu theo tháng/danh mục/nhân viên → `Orders` join `Order Details` join `Products`/`Categories`, tính `UnitPrice * Quantity * (1 - Discount)`.
- Top khách hàng theo doanh thu (Pareto 80/20) → gom nhóm theo `CustomerID` trên `Orders`/`Order Details`.
- Độ trễ giao hàng trung bình → `AVG(ShippedDate - RequiredDate)` trên `Orders`.
- Sơ đồ tổ chức nhân sự → truy vấn đệ quy trên `Employees.ReportsTo`.
- Sản phẩm cần đặt hàng lại → `Products` where `UnitsInStock <= ReorderLevel`.
- Phân bổ nhân viên theo khu vực địa lý → `Employees` → `EmployeeTerritories` → `Territories` → `Region`.

---

*(Hết tài liệu)*