# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

## Đáp án lựa chọn

**Phương án C**

## Phân tích

Phương án C là lựa chọn đúng nhất vì thể hiện đầy đủ quy trình **Iterative Prompting** đã học, gồm ba bước:

1. **Đánh giá (Evaluate):** Đọc và đánh giá kết quả AI sinh ra, nhận thấy thuật toán hiện tại duyệt từ `2` đến `n - 1` nên hiệu năng chưa tốt đối với các số lớn.

2. **Nhận diện lỗi (Identify):** Xác định rõ điểm chưa tối ưu là phạm vi vòng lặp quá lớn, khiến độ phức tạp của thuật toán là **O(n)**.

3. **Tinh chỉnh (Refine):** Tiếp tục sử dụng chính cuộc trò chuyện hiện tại để phản hồi cho AI, yêu cầu sửa thuật toán chỉ duyệt đến **căn bậc hai của n (`Math.sqrt(n)`)**, giúp giảm độ phức tạp xuống **O(√n)** mà vẫn giữ nguyên kết quả kiểm tra số nguyên tố.

Việc giữ nguyên phiên chat giúp AI tận dụng toàn bộ ngữ cảnh của cuộc trao đổi trước đó, từ đó hiểu rõ yêu cầu, hạn chế việc lặp lại thông tin và tạo ra kết quả chính xác hơn.

## Phân tích các phương án còn lại

### Phương án A

Phương án A không áp dụng quy trình Iterative Prompting vì bỏ qua cơ hội tận dụng AI để cải thiện kết quả. Việc tự viết lại toàn bộ mã nguồn làm mất lợi ích của quá trình cộng tác với AI và không khai thác khả năng tinh chỉnh phản hồi theo từng vòng lặp.

### Phương án B

Phương án B mở một cuộc trò chuyện mới và chỉ thay đổi cách viết của prompt mà không cung cấp phản hồi về điểm chưa tối ưu của lời giải trước. AI sẽ mất toàn bộ ngữ cảnh của cuộc hội thoại cũ và có thể tiếp tục tạo ra lời giải tương tự, không giải quyết được nguyên nhân gốc của vấn đề.