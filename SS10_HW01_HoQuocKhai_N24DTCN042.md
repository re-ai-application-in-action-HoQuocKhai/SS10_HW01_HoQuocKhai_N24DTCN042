# BÀI 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa (Dạng Phân tích)

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

## 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất.

## 2. Phân tích lý do chọn Phương án B (Sức mạnh của Antigravity)
Phương án B phát huy triệt để sức mạnh của công cụ AI Agent cấp cao (như Antigravity) nhờ các ưu điểm vượt trội sau:
- **Tầm nhìn toàn cục (Workspace-level Context):** Khác với các AI thông thường, Antigravity có khả năng *index* (lập chỉ mục) toàn bộ workspace. Khi được yêu cầu xuất phát từ endpoint `/api/v1/checkout`, AI tự động biết cách "mò" (trace) sang các file Service, Repository và Security Filter liên đới mà không cần con người mớm từng file.
- **Tự động xâu chuỗi Logic nghiệp vụ:** Bằng cách sử dụng Role-playing (System Analyst) và chỉ định chuẩn đầu ra (Use Case SRS: Pre-conditions, Main flow, Exceptions), Antigravity sẽ tự động xâu chuỗi các đoạn code kỹ thuật rời rạc thành một câu chuyện nghiệp vụ liền mạch và chuyên nghiệp.

## 3. Phân tích lỗ hổng và rủi ro của Phương án A và Phương án C

**Lý do loại trừ Phương án A (Github Copilot Chat trong VSCode):**
- **Thất thoát ngữ cảnh (Context Loss) do tầm nhìn hẹp:** Copilot Chat thường chỉ hoạt động hiệu quả trên phạm vi file đang mở (Active File) hoặc vùng code được bôi đen. 
- **Lắp ghép thủ công (Manual Stitching):** Việc giải thích từng đoạn code rời rạc sẽ khiến người lập trình viên rơi vào ma trận râu ông nọ cắm cằm bà kia. Bạn sẽ phải tự dùng não bộ để nhớ xem logic ở Controller truyền dữ liệu sang Service như thế nào, dẫn đến mất rất nhiều thời gian tổng hợp mà rủi ro sai sót nghiệp vụ lại cực kỳ cao.

**Lý do loại trừ Phương án C (Copy thủ công vào ChatGPT/Gemini Web):**
- **Điểm mù dữ liệu (Data Blindspot):** Bạn cho rằng logic chỉ nằm ở 5 file, nhưng thực tế luồng thanh toán có thể âm thầm gọi đến một file `PaymentUtils.java` hoặc một `GlobalExceptionHandler.java` nằm ở thư mục khác. Việc copy thủ công sẽ bỏ sót hoàn toàn các file ngầm này.
- **Giới hạn Token (Token Limit Exceeded):** Nếu 5 file code quá dài, việc dán toàn bộ vào giao diện web có thể làm tràn bộ nhớ ngữ cảnh của LLM, khiến AI bị "ảo giác" (Hallucination), quên mất phần đầu của đoạn code hoặc sinh ra tài liệu SRS bị cắt xén, thiếu sót các Exception quan trọng.
