# TÀI LIỆU SƠ ĐỒ TRẠNG THÁI (STATE CHART) - PHUCNGUYEN RESORT & TOUR HUB

Tài liệu này phân tích và liệt kê chi tiết các trạng thái (states), các bước chuyển trạng thái (transitions), và mã nguồn PlantUML hoàn chỉnh cho các thực thể cốt lõi trong hệ thống quản lý resort tích hợp **PhucNguyen Resort & Tour Hub** dựa trên tài liệu đặc tả `SWP391-HOS-02.docx`.

Hệ thống bao gồm 4 luồng nghiệp vụ lớn có vòng đời trạng thái phức tạp cần quản lý:
1. **Vòng đời Đặt phòng (Room Booking Lifecycle)**: Tích hợp chính sách hủy phòng và cọc.
2. **Trạng thái Phòng vật lý (Physical Room Status)**: Quản lý buồng phòng theo chuẩn AHLEI.
3. **Quy trình Đơn gọi món F&B (Food Order / KOT Workflow)**: Theo quy trình KOT của nhà hàng.
4. **Vòng đời Hóa đơn Tổng hợp (Consolidated Invoice Lifecycle)**: Quản lý thanh toán tích hợp trước khi Checkout.

---

## 1. Sơ đồ Trạng thái Đặt phòng (Room Booking State Chart)

Vòng đời này theo sát chu kỳ của khách lưu trú (Guest Cycle) kết hợp chính sách hủy phòng và quy định pháp lý (Nghị định 356/2025/NĐ-CP và Luật Cư trú 2020).

### Danh sách các Trạng thái (States)

| Tên Trạng thái (PlantUML ID) | Tên Tiếng Việt | Mô tả chi tiết |
| :--- | :--- | :--- |
| **PendingPayment** | Chờ thanh toán cọc | Khách đã tạo yêu cầu đặt phòng (UC07) nhưng chưa thanh toán tiền đặt cọc trực tuyến qua cổng thanh toán (Stripe/VNPay). |
| **Confirmed** | Đã xác nhận | Đặt cọc đã được thanh toán thành công. Đơn đặt phòng có hiệu lực và giữ phòng trên hệ thống. |
| **CheckedIn** | Đang lưu trú (Occupied) | Khách đã đến resort, làm thủ tục nhận phòng vật lý (UC09) và khai báo tạm trú theo quy định. |
| **CheckedOut** | Đã hoàn thành thủ tục | Khách đã trả phòng, thanh toán toàn bộ hóa đơn tổng hợp và rời resort (Departure). |
| **Cancelled_WithRefund** | Đã hủy - Hoàn cọc | Đơn đặt phòng bị hủy trước thời điểm nhận phòng hơn 48 giờ. Khách được hoàn 100% tiền cọc (Quy tắc 5.3). |
| **Cancelled_NoRefund** | Đã hủy - Mất cọc | Đơn đặt phòng bị hủy trong vòng 48 giờ trước thời điểm nhận phòng. Không hoàn lại tiền cọc (Quy tắc 5.3). |

### Danh sách các Bước chuyển (Transitions)

| Trạng thái Nguồn | Trạng thái Đích | Sự kiện kích hoạt (Trigger) | Điều kiện kiểm tra (Guard) | Hành động thực hiện (Action) |
| :--- | :--- | :--- | :--- | :--- |
| **[*]** | **PendingPayment** | Khách chọn phòng và nhấn "Đặt phòng" | Không | Hệ thống tạo record đặt phòng ở trạng thái chờ cọc, khóa tạm thời phòng tránh double-booking. |
| **PendingPayment** | **Confirmed** | Khách thanh toán cọc thành công qua cổng thanh toán (UC07) | Thời gian thanh toán hợp lệ | Gửi email xác nhận đặt phòng kèm mã QR (UC02). |
| **PendingPayment** | **Cancelled_WithRefund** | Hết hạn thời gian thanh toán cọc hoặc khách tự hủy trước khi thanh toán | Hết thời gian chờ cọc | Mở khóa phòng trên hệ thống. |
| **Confirmed** | **Cancelled_WithRefund** | Khách gửi yêu cầu hủy phòng | `thời gian hủy` > 48 giờ trước ngày Check-in | Hoàn tiền 100% qua API cổng thanh toán, gửi email xác nhận hủy. |
| **Confirmed** | **Cancelled_NoRefund** | Khách gửi yêu cầu hủy phòng | `thời gian hủy` <= 48 giờ trước ngày Check-in | Giữ lại tiền cọc, gửi email xác nhận hủy phòng không hoàn tiền. |
| **Confirmed** | **CheckedIn** | Lễ tân làm thủ tục Check-in cho khách (UC09) | Đã điền đủ thông tin cư trú (Tên, DOB, Passport/ID) | Cập nhật phòng vật lý thành `Occupied_Clean`. Khởi tạo Hóa đơn tổng hợp (Folio). |
| **CheckedIn** | **CheckedOut** | Lễ tân thực hiện Check-out (UC09) | `Tất cả hóa đơn dịch vụ (F&B, Tours) đã thanh toán` (Quy tắc 5.2) | Cập nhật phòng vật lý thành `Vacant_Dirty`. Xuất hóa đơn cuối cùng đã trả. |
| **CheckedOut** | **[*]** | Hệ thống tự động/Khách yêu cầu xóa thông tin cá nhân (UC05) | Khách đã hoàn thành lưu trú | Mã hóa/Anonymize thông tin Passport, ID (Tuân thủ Nghị định 356/2025). |

### Mã nguồn PlantUML

```plantuml
@startuml RoomBookingStateChart
title Sơ đồ trạng thái Đặt phòng (Room Booking State Chart)
left to right direction
skinparam StateAttributeFontColor blue
skinparam state {
    BackgroundColor LightYellow
    BorderColor DarkGoldenRod
    ArrowColor SaddleBrown
}

state "Chờ thanh toán cọc\n(PendingPayment)" as PendingPayment
state "Đã xác nhận đặt phòng\n(Confirmed)" as Confirmed
state "Đang lưu trú\n(CheckedIn)" as CheckedIn
state "Đã hoàn thành thủ tục\n(CheckedOut)" as CheckedOut
state "Đã hủy - Hoàn cọc\n(Cancelled_WithRefund)" as Cancelled_WithRefund
state "Đã hủy - Mất cọc\n(Cancelled_NoRefund)" as Cancelled_NoRefund

[*] --> PendingPayment : Khách gửi yêu cầu đặt phòng (UC07)
PendingPayment --> Confirmed : Thanh toán cọc thành công (UC07)
PendingPayment --> Cancelled_WithRefund : Quá hạn thanh toán cọc (Timeout)

Confirmed --> Cancelled_WithRefund : Khách hủy phòng > 48h trước check-in\n[Hoàn cọc 100%]
Confirmed --> Cancelled_NoRefund : Khách hủy phòng <= 48h trước check-in\n[Không hoàn cọc]

Confirmed --> CheckedIn : Làm thủ tục Check-in (UC09)\n[Đã thu thập thông tin cư trú (Luật Cư trú 2020)]

CheckedIn --> CheckedOut : Làm thủ tục Check-out (UC09)\n[Guard: Hóa đơn tổng hợp đã thanh toán (UC21)]

CheckedOut --> [*] : Yêu cầu xóa dữ liệu cá nhân (UC05)\n[Anonymized per Decree 356/2025]
Cancelled_WithRefund --> [*]
Cancelled_NoRefund --> [*]
@enduml
```

---

## 2. Sơ đồ Trạng thái Phòng vật lý (Physical Room Status)

Phản ánh tình trạng hoạt động và buồng phòng thực tế của resort theo tiêu chuẩn khách sạn AHLEI và TCVN 4391:2015.

### Danh sách các Trạng thái (States)

| Tên Trạng thái (PlantUML ID) | Tên Tiếng Việt | Mô tả chi tiết |
| :--- | :--- | :--- |
| **Vacant_Clean** | Trống - Sạch | Phòng đang trống, đã được dọn sạch và kiểm tra kỹ lưỡng, sẵn sàng cho khách mới Check-in. |
| **Occupied_Clean** | Có khách - Sạch | Khách đang lưu trú tại phòng và phòng vừa được dọn dẹp sạch sẽ. |
| **Occupied_Dirty** | Có khách - Bẩn | Khách đang lưu trú nhưng phòng cần dọn dẹp định kỳ (phát sinh sau ngày ở hoặc theo yêu cầu). |
| **Vacant_Dirty** | Trống - Bẩn | Khách vừa thực hiện Check-out, phòng trống nhưng bẩn, cần dọn dẹp trước khi đón khách tiếp theo. |
| **Maintenance** | Đang bảo trì | Phòng bị hỏng hóc thiết bị hoặc bảo trì định kỳ, không thể đón khách lưu trú. |

### Danh sách các Bước chuyển (Transitions)

| Trạng thái Nguồn | Trạng thái Đích | Sự kiện kích hoạt (Trigger) | Điều kiện kiểm tra (Guard) | Hành động thực hiện (Action) |
| :--- | :--- | :--- | :--- | :--- |
| **[*]** | **Vacant_Clean** | Khởi tạo ban đầu | Không | Đưa phòng vào trạng thái hoạt động bình thường. |
| **Vacant_Clean** | **Occupied_Clean** | Lễ tân làm thủ tục Check-in cho khách (UC09) | Đơn đặt phòng hợp lệ | Giao khóa phòng cho khách. |
| **Occupied_Clean** | **Occupied_Dirty** | Qua một ngày lưu trú hoặc khách yêu cầu dọn phòng | Không | Đưa phòng vào danh sách cần dọn dẹp hàng ngày. |
| **Occupied_Dirty** | **Occupied_Clean** | Nhân viên buồng phòng dọn dẹp xong | Khách vẫn đang lưu trú | Cập nhật phòng sạch sẽ. |
| **Occupied_Clean** | **Vacant_Dirty** | Khách làm thủ tục Check-out (UC09) | Check-out hoàn tất | Phòng được chuyển sang trạng thái chờ dọn dẹp tổng thể. |
| **Occupied_Dirty** | **Vacant_Dirty** | Khách làm thủ tục Check-out (UC09) | Check-out hoàn tất | Phòng chuyển sang trạng thái chờ dọn dẹp tổng thể. |
| **Vacant_Dirty** | **Vacant_Clean** | Nhân viên dọn dẹp xong và giám sát xác nhận sạch | Không | Phòng sẵn sàng bán cho khách tiếp theo. |
| **Vacant_Clean** | **Maintenance** | Phát hiện hư hỏng hoặc đến lịch bảo trì định kỳ | Không | Khóa phòng, không cho phép đặt. |
| **Vacant_Dirty** | **Maintenance** | Lễ tân/Dọn phòng phát hiện hỏng hóc nghiêm trọng sau khi khách trả phòng | Không | Gửi phiếu yêu cầu sửa chữa đến bộ phận kỹ thuật. |
| **Maintenance** | **Vacant_Clean** | Bộ phận kỹ thuật hoàn tất sửa chữa và buồng phòng đã dọn dẹp sạch | Không | Mở khóa phòng lại trên hệ thống. |

### Mã nguồn PlantUML

```plantuml
@startuml PhysicalRoomStateChart
title Sơ đồ trạng thái Phòng vật lý (Physical Room Status State Chart)
skinparam state {
    BackgroundColor LightCyan
    BorderColor DarkCyan
    ArrowColor Teal
}

state "Trống - Sạch\n(Vacant_Clean)" as Vacant_Clean
state "Có khách - Sạch\n(Occupied_Clean)" as Occupied_Clean
state "Có khách - Bẩn\n(Occupied_Dirty)" as Occupied_Dirty
state "Trống - Bẩn\n(Vacant_Dirty)" as Vacant_Dirty
state "Đang bảo trì\n(Maintenance)" as Maintenance

[*] --> Vacant_Clean : Khởi tạo trạng thái phòng
Vacant_Clean --> Occupied_Clean : Làm thủ tục Check-in (UC09)
Occupied_Clean --> Occupied_Dirty : Qua ngày hoặc khách sử dụng phòng
Occupied_Dirty --> Occupied_Clean : Buồng phòng thực hiện dọn dẹp trong kỳ lưu trú

Occupied_Clean --> Vacant_Dirty : Làm thủ tục Check-out (UC09)
Occupied_Dirty --> Vacant_Dirty : Làm thủ tục Check-out (UC09)

Vacant_Dirty --> Vacant_Clean : Buồng phòng dọn dẹp và kiểm tra xong (UC10)

Vacant_Clean --> Maintenance : Phát hiện sự cố/Bảo trì định kỳ (UC10)
Vacant_Dirty --> Maintenance : Phát hiện hư hại khi khách trả phòng (UC10)
Maintenance --> Vacant_Clean : Bảo trì hoàn thành & Dọn dẹp sạch (UC10)
@enduml
```

---

## 3. Sơ đồ Trạng thái Đơn gọi món (Food Order / KOT State Chart)

Quản lý luồng đặt món ăn từ phòng (Room Service) theo quy trình KOT (Kitchen Order Ticket) tích hợp trực tiếp vào hóa đơn phòng.

### Danh sách các Trạng thái (States)

| Tên Trạng thái (PlantUML ID) | Tên Tiếng Việt | Mô tả chi tiết |
| :--- | :--- | :--- |
| **Pending** | Đang chờ xử lý | Khách lưu trú gửi đơn gọi món qua ứng dụng (UC11) hoặc gọi điện trực tiếp, đơn hàng được tạo trên hệ thống POS. |
| **Cooking** | Đang chế biến / Chuẩn bị | Nhà bếp tiếp nhận KOT và bắt đầu nấu nướng/chuẩn bị đồ ăn thức uống (UC13). |
| **Delivered** | Đã phục vụ / Đã giao | Nhân viên F&B giao món ăn đến tận phòng cho khách lưu trú (UC13). |
| **ChargedToRoom** | Đã ghi nợ vào phòng | Chi phí đơn hàng được đẩy vào Folio (Hóa đơn phòng) của khách dưới hình thức ký nợ phòng (UC14). |

### Danh sách các Bước chuyển (Transitions)

| Trạng thái Nguồn | Trạng thái Đích | Sự kiện kích hoạt (Trigger) | Điều kiện kiểm tra (Guard) | Hành động thực hiện (Action) |
| :--- | :--- | :--- | :--- | :--- |
| **[*]** | **Pending** | Khách chọn món và nhấn nút "Đặt món" (UC11) | Khách đang lưu trú tại resort | Tạo đơn KOT ở trạng thái chờ duyệt, thông báo tới màn hình bếp. |
| **Pending** | **Cooking** | Nhà bếp chấp nhận làm món (UC13) | Không | Bếp in KOT hoặc hiển thị trên màn hình bếp, chuyển sang chuẩn bị. |
| **Cooking** | **Delivered** | Nhân viên phục vụ nhận món từ bếp và giao đến phòng khách | Không | Giao món ăn kèm biên lai ký tên cho khách. |
| **Delivered** | **ChargedToRoom** | Nhân viên F&B bấm chọn "Charge to Room" (Ghi nợ phòng) (UC14) | Khách ký nhận biên lai | Đẩy chi phí món ăn vào bảng `Guest_Folio` tương ứng với phòng đang lưu trú để cộng dồn vào hóa đơn tổng. |
| **ChargedToRoom** | **[*]** | Hóa đơn phòng được thanh toán lúc Check-out (UC21) | Không | Kết thúc vòng đời đơn gọi món (Đã quyết toán). |

### Mã nguồn PlantUML

```plantuml
@startuml FoodOrderStateChart
title Sơ đồ trạng thái Đơn gọi món (Food Order / KOT State Chart)
skinparam state {
    BackgroundColor LightPink
    BorderColor Crimson
    ArrowColor Maroon
}

state "Đang chờ xử lý\n(Pending)" as Pending
state "Đang chế biến\n(Cooking)" as Cooking
state "Đã phục vụ/Giao món\n(Delivered)" as Delivered
state "Đã ghi nợ vào phòng\n(ChargedToRoom)" as ChargedToRoom

[*] --> Pending : Khách lưu trú gọi món qua Room Service (UC11)
Pending --> Cooking : Đầu bếp tiếp nhận đơn hàng (UC13)
Cooking --> Delivered : Nhân viên phục vụ giao món đến phòng (UC13)
Delivered --> ChargedToRoom : Nhân viên ghi nợ chi phí vào Folio phòng (UC14)
ChargedToRoom --> [*] : Quyết toán hóa đơn lúc Check-out (UC21)
@enduml
```

---

## 4. Sơ đồ Trạng thái Hóa đơn Tổng hợp (Consolidated Invoice State Chart)

Quản lý tất cả các khoản chi phí phát sinh trong kỳ nghỉ của khách hàng từ khi Check-in đến khi thanh toán toàn bộ lúc Check-out.

### Danh sách các Trạng thái (States)

| Tên Trạng thái (PlantUML ID) | Tên Tiếng Việt | Mô tả chi tiết |
| :--- | :--- | :--- |
| **Draft** | Hóa đơn nháp / Folio | Hóa đơn được tạo tự động ngay khi khách làm thủ tục Check-in thành công. Trạng thái này tích lũy toàn bộ chi phí (Tiền phòng, Đơn F&B ký nợ, Tour booking). |
| **Generated** | Đã xuất hóa đơn | Khi khách yêu cầu Check-out, Lễ tân thực hiện đóng folio và xuất Hóa đơn tổng hợp cuối cùng (UC20). Ở trạng thái này, không thể thêm bất kỳ chi phí dịch vụ nào nữa. |
| **Paid** | Đã thanh toán | Khách thanh toán hóa đơn bằng tiền mặt hoặc thẻ tín dụng/chuyển khoản (UC21) thành công. |

### Danh sách các Bước chuyển (Transitions)

| Trạng thái Nguồn | Trạng thái Đích | Sự kiện kích hoạt (Trigger) | Điều kiện kiểm tra (Guard) | Hành động thực hiện (Action) |
| :--- | :--- | :--- | :--- | :--- |
| **[*]** | **Draft** | Khách Check-in thành công | Không | Khởi tạo Folio phòng, nạp tiền phòng ban đầu (trừ đi cọc đã đóng trước đó nếu có). |
| **Draft** | **Draft** | Khách sử dụng dịch vụ phụ trợ (đặt tour UC16 hoặc gọi món ăn UC14) | Khách vẫn đang ở (`CheckedIn`) | Cộng dồn các chi phí chưa thanh toán vào Folio phòng. |
| **Draft** | **Generated** | Lễ tân nhấn nút chuẩn bị Check-out trên dashboard (UC20) | Không | Khóa Folio, tính toán tổng tiền phải thanh toán bao gồm tiền phòng và toàn bộ chi phí phụ trợ chưa trả. |
| **Generated** | **Paid** | Khách thanh toán hóa đơn bằng các phương thức được hỗ trợ (UC21) | Thanh toán thành công | Lưu hóa đơn và ghi nhận doanh thu, chuyển trạng thái đơn đặt phòng sang `CheckedOut`, cho phép khách rời resort. |
| **Paid** | **[*]** | Đóng giao dịch | Không | Lưu trữ hóa đơn phục vụ công tác kế toán và báo cáo doanh thu (UC23, UC24). |

### Mã nguồn PlantUML

```plantuml
@startuml ConsolidatedInvoiceStateChart
title Sơ đồ trạng thái Hóa đơn Tổng hợp (Consolidated Invoice State Chart)
skinparam state {
    BackgroundColor HoneyDew
    BorderColor DarkGreen
    ArrowColor Green
}

state "Hóa đơn nháp\n(Draft)" as Draft
state "Đã xuất hóa đơn\n(Generated)" as Generated
state "Đã thanh toán\n(Paid)" as Paid

[*] --> Draft : Tạo Folio khi khách làm thủ tục Check-in (UC09)
Draft --> Draft : Cập nhật thêm chi phí phòng, dịch vụ F&B (UC14), hoặc Tour booking (UC16)
Draft --> Generated : Lễ tân chuẩn bị thủ tục Check-out & Xuất hóa đơn (UC20)
Generated --> Paid : Khách thanh toán bằng Tiền mặt/Thẻ tín dụng (UC21)
Paid --> [*] : Hoàn thành thủ tục Check-out (Hóa đơn lưu kho)
@enduml
```
