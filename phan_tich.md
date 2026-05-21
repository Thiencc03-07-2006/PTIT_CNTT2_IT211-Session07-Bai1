# Phân tích

## 1. Vấn đề hiện tại

Trong TransactionService, logic đo thời gian thực thi bằng System.currentTimeMillis() được chèn trực tiếp vào từng phương thức. Điều này làm mã nguồn bị lặp lại và khó bảo trì khi cần thay đổi cách ghi log.

## 2. Nguyên tắc thiết kế bị vi phạm

### Single Responsibility Principle

Lớp TransactionService vừa thực hiện nghiệp vụ xử lý giao dịch vừa đảm nhận việc ghi log hiệu năng. Một lớp nên chỉ có một trách nhiệm duy nhất.

### Separation of Concerns

Chức năng đo thời gian thực thi là mối quan tâm xuyên suốt nhưng lại bị trộn lẫn với logic nghiệp vụ, làm giảm tính rõ ràng của mã nguồn.

### DRY

Mã đo thời gian được lặp lại ở nhiều phương thức khác nhau. Khi cần thay đổi cách ghi log phải chỉnh sửa tại nhiều vị trí.

## 3. Giải pháp

Sử dụng Spring AOP với @Around Advice để tự động đo thời gian thực thi cho tất cả phương thức trong package com.bank.digital.transaction.service.

Aspect sẽ:

* Ghi nhận thời điểm bắt đầu thực thi.
* Thực thi phương thức nghiệp vụ.
* Tính thời gian thực thi.
* In ra tên phương thức và số milliseconds đã sử dụng.

Nhờ đó TransactionService chỉ chứa logic nghiệp vụ, mã nguồn gọn gàng và dễ bảo trì hơn.
