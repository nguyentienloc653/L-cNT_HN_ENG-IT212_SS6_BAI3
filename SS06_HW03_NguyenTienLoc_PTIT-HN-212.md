# BÀI 3: Refactor & Nâng cấp Giao dịch (Production-Ready Design)

---

## 1. Phân tích lỗ hổng nghiêm trọng của code ban đầu

Đoạn code `OrderPlacementService` có nhiều vấn đề nghiêm trọng:

### 1.1 Lỗi dữ liệu & null safety
- `inventoryRepository.findById(...).orElse(null)` → có nguy cơ **NullPointerException**
- Không kiểm tra:
    - order null
    - item list rỗng
    - product null

---

### 1.2 Thiếu kiểm tra tồn kho
- Không validate:
    - stock < quantity
- Dẫn đến:
    - stock âm
    - data corruption

---

### 1.3 Thiếu transactional integrity
- Workflow gồm 3 bước:
    1. Trừ kho
    2. Thanh toán
    3. Lưu đơn hàng

❌ Không có rollback khi payment fail  
➡️ Hệ thống có thể:
- trừ kho nhưng thanh toán thất bại
- tạo đơn hàng không hợp lệ

---

### 1.4 Thiếu logging & observability
- Không có log tracking
- Không debug được failure stage

---

### 1.5 Thiếu domain exception handling
- Không có:
    - `OutOfStockException`
    - `PaymentFailedException`

---

## 2. Prompt Refinement Chain (3 vòng cải tiến)

---

## 🔵 Vòng 1: Robustness Prompt

```text
Refactor code Java OrderPlacementService.

Yêu cầu:
- Validate input:
  + order != null
  + order.getItems() != null && not empty
- Check product tồn tại, nếu null throw ProductNotFoundException
- Check stock:
  + nếu stock < quantity → throw OutOfStockException
- Nếu payment gateway fail → throw PaymentFailedException
- Không được dùng null unsafe code
- Giữ nguyên logic nghiệp vụ