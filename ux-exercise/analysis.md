# UX exercise — V-App V-AI

## Sản phẩm: V-App — Trợ lý AI V-AI (chatbot + context-aware assistant)

---

## 4 paths

### 1. AI đúng
- User hỏi thông tin chung (vd: tin tức, kiến thức)
- AI trả lời đầy đủ + có trích dẫn nguồn
- User cảm thấy đáng tin hơn nhờ có nguồn
- UI: hiển thị câu trả lời + link nguồn, không cần xác nhận

---

### 2. AI không chắc
- User hỏi: "Thời tiết hôm nay"
- AI không có thông tin location nhưng **không hỏi lại**
- Không có:
  - câu hỏi làm rõ
  - gợi ý lựa chọn (Hà Nội, TP.HCM...)
- AI vẫn trả lời như thể chắc chắn

**Vấn đề:**
- Không có cơ chế thể hiện uncertainty
- System chọn “always answer” thay vì “ask when needed”

---

### 3. AI sai
- AI trả lời thời tiết tại TP.HCM trong khi user ở Hà Nội
- User phát hiện sai và hỏi lại
- AI phản hồi:
  - không nhận lỗi rõ ràng
  - giải thích "không có quyền truy cập thông tin cá nhân"

**Vấn đề:**
- Tự mâu thuẫn:
  - vừa suy đoán location
  - vừa nói không có quyền truy cập
- Không có cơ chế sửa lỗi hiệu quả

---

### 4. User mất niềm tin
- User cung cấp lại thông tin đúng: "Tôi ở Hà Nội"
- System:
  - không sử dụng thông tin mới
  - trả lỗi hệ thống
  - không retry hoặc recover

**Vấn đề:**
- Không có recovery flow
- Không có session memory
- Không có fallback (manual input / setting)

---

## Path yếu nhất: Path 2 (AI không chắc)

- AI không bao giờ hỏi lại khi thiếu context
- Đây là nguyên nhân gốc dẫn đến:
  - trả lời sai (Path 3)
  - mất niềm tin (Path 4)

**Insight:**
> AI không thất bại vì không biết, mà vì không được thiết kế để thừa nhận nó không biết.

---

## Breaking points

1. Không hỏi khi thiếu context  
→ dẫn đến sai ngay từ đầu  

2. Giả vờ chắc chắn (assume location)  
→ tạo false trust  

3. Không recover sau khi user sửa (**quan trọng nhất**)  
→ system không dùng input mới + bị lỗi  

---

## Gap marketing vs thực tế

**Marketing:**
- AI hiểu context người dùng
- Cá nhân hóa trải nghiệm
- Trợ lý thông minh

**Thực tế:**
- Không xác định được context (location)
- Không hỏi lại khi thiếu dữ liệu
- Không sử dụng thông tin user cung cấp trong session
- Không recover khi xảy ra lỗi

**Gap lớn nhất:**
> Sản phẩm được thiết kế để luôn trả lời, nhưng không có khả năng hỏi và sửa sai.

---

## Sketch

(Ảnh đính kèm: sketch.jpg)

### As-is
- User hỏi → AI tự đoán context → trả lời sai  
- User sửa → system lỗi → không recover  

### To-be
- User hỏi → AI detect thiếu context → hỏi lại  
- User cung cấp → AI trả lời đúng + nguồn  
- Nếu lỗi → retry + giữ context  

---

## Data Flywheel (cải tiến)

- User Input → AI Response → User Feedback  
→ Summarize + Filter → Memory → cải thiện lần sau  

**Key improvement:**
- Có memory
- Có learning từ cả đúng và sai
- Có context injection vào prompt

---

## Insight

> Một hệ AI tốt không chỉ trả lời đúng, mà còn phải biết hỏi khi thiếu thông tin và sửa sai khi cần.