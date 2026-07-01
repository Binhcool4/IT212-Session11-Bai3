## Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

### 1. Lý do thất bại của prompt cũ
Cách tiếp cận "giao phó hoàn toàn cho AI" bằng prompt *"Tìm lỗi và sửa code giúp tôi"* thất bại vì AI không thể tự suy đoán **luật nghiệp vụ (Business Rule)** của doanh nghiệp.
Về mặt cú pháp lập trình, biểu thức `order.getTotalAmount() > 500000` là hoàn toàn đúng và không gây ra lỗi (bug syntax/runtime). Vì vậy, khi thiếu Context nghiệp vụ, AI sẽ mặc định đoạn code đó đang chạy đúng ý định và chỉ tập trung vào việc tối ưu hóa hình thức (như rút gọn if-else thành toán tử 3 ngôi) chứ không phát hiện ra lỗi sai về mặt kinh doanh (Business Logic Error).

### 2. Prompt nâng cao đã thiết kế

```markdown
Đóng vai Senior Java Developer.
Nhiệm vụ: Phân tích lỗi logic nghiệp vụ và tái cấu trúc (refactor) hàm kiểm tra điều kiện Freeship cho dự án TechShop.
Ngữ cảnh (Business Rule): Theo quy định, "Đơn hàng từ 500.000 VNĐ trở lên mới được freeship". Khách hàng đang khiếu nại vì mã nguồn hiện tại khiến các đơn đúng 500.000 VNĐ vẫn bị tính phí vận chuyển.
Ràng buộc: 
- Đối chiếu luật nghiệp vụ để sửa lại toán tử so sánh cho chuẩn xác.
- Refactor hàm theo chuẩn Clean Code: Loại bỏ hoàn toàn khối lệnh if-else thừa (trả về trực tiếp biểu thức boolean).
Định dạng: Cung cấp trực tiếp kết quả mã nguồn Java vào một khối code block, không cần giải thích gì thêm.


public boolean isEligibleForFreeship(Order order) {
    // Đã sửa toán tử thành ">=" theo đúng nghiệp vụ và loại bỏ if-else thừa
    return order.getTotalAmount() >= 500000;
}