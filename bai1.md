# BÀI 1: Phân tích & Lựa chọn Prompt tối ưu hóa mã nguồn

## 1. Đáp án lựa chọn

**Chọn phương án B**.

---

## 2. Vì sao phương án B là prompt tối ưu nhất?

Phương án B là lựa chọn tốt nhất vì nó chứa gần như đầy đủ **5 thành phần quan trọng của một prompt chất lượng**: **Vai trò (Role), Mục tiêu (Goal), Ngữ cảnh (Context), Ràng buộc (Constraints), Định dạng đầu ra (Output Format)**. Nhờ đó, AI có thể hiểu đúng bài toán, thực hiện đúng hướng refactor mong muốn và giảm nguy cơ làm sai logic nghiệp vụ.

### 2.1. Phân tích theo 5 thành phần của prompt

---

### a) Vai trò (Role)

Phương án B mở đầu bằng câu:

> **"Hãy đóng vai trò là một Java Senior Developer."**

Đây là thành phần **Vai trò** rất rõ ràng. Khi được gán vai trò là một **Java Senior Developer**, AI sẽ có xu hướng:

* ưu tiên cách viết theo tư duy kỹ sư phần mềm giàu kinh nghiệm;
* chú trọng tính dễ đọc, dễ bảo trì;
* refactor theo hướng Clean Code thay vì chỉ “sửa cho chạy được”;
* cân nhắc việc bảo toàn nghiệp vụ khi chỉnh sửa code.

Trong bối cảnh bài toán yêu cầu **tái cấu trúc mã nguồn Java cũ**, việc chỉ định vai trò như vậy là cực kỳ phù hợp.

---

### b) Mục tiêu (Goal)

Phương án B nêu mục tiêu rất cụ thể:

> **"Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."**

Điểm mạnh ở đây là mục tiêu không hề mơ hồ, mà chỉ rõ:

* **đối tượng cần refactor**: `class DiscountService`;
* **vấn đề cần xử lý**: `logic rẽ nhánh lồng nhau phức tạp`;
* **hướng refactor cụ thể**: `guard clauses / return sớm`.

Như vậy AI không chỉ biết “cần làm cho code đẹp hơn”, mà còn biết **chính xác phải chuyển từ nested if-else sang guard clauses**. Đây là yếu tố quyết định để đầu ra bám sát đề bài.

---

### c) Ngữ cảnh (Context)

Ngữ cảnh của bài toán đã được gắn trực tiếp với đoạn mô tả:

* đây là **mã nguồn Java cũ**;
* class hiện tại có **quá nhiều if-else lồng nhau**;
* mục tiêu là **làm sạch mã nguồn nhưng vẫn giữ nguyên nghiệp vụ tính chiết khấu**.

Phương án B tận dụng tốt ngữ cảnh đó khi gọi đúng tên class `DiscountService` và mô tả đúng bản chất vấn đề là **logic rẽ nhánh lồng nhau phức tạp**. Điều này giúp AI hiểu rằng đây là một bài **refactor cấu trúc điều kiện**, chứ không phải tối ưu hiệu năng, rút gọn cú pháp hay thay đổi thiết kế toàn bộ hệ thống.

---

### d) Ràng buộc (Constraints)

Đây là điểm khiến phương án B vượt trội hơn hẳn A và C. Prompt B đưa ra các ràng buộc rất rõ:

* **"Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu"**
* **"không thay đổi kiểu dữ liệu đầu vào/đầu ra"**
* **"sử dụng Java 11"**

Các ràng buộc này rất quan trọng vì bài toán refactor luôn tiềm ẩn nguy cơ **sửa đúng cú pháp nhưng sai nghiệp vụ**. Nếu không khóa chặt phạm vi thay đổi, AI có thể:

* đổi tên method hoặc đổi kiểu dữ liệu;
* gộp logic theo cách làm thay đổi kết quả chiết khấu;
* sử dụng cú pháp hoặc tính năng không tương thích với Java 11;
* tự ý “tối ưu” bằng cách viết theo hướng khác với yêu cầu.

Nhờ có phần ràng buộc, prompt B buộc AI phải **refactor phần cấu trúc code** nhưng **không được đụng vào hành vi nghiệp vụ**.

---

### e) Định dạng đầu ra (Output Format)

Phương án B còn chỉ rõ:

> **"Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."**

Điều này mang lại 2 lợi ích:

1. **Đầu ra nhất quán và dễ dùng**
   Người dùng nhận được ngay **code Java hoàn chỉnh**, có thể đọc hoặc copy để thử nghiệm.

2. **Có phần giải thích ngắn**
   Không chỉ nhận code, người dùng còn hiểu **AI đã refactor theo hướng nào**, guard clause được áp dụng ra sao.

Một prompt tốt không chỉ nói *làm gì*, mà còn nên nói *trả kết quả như thế nào*. Phương án B làm rất tốt điều này.

---

## 3. Kết luận: Vì sao B là tối ưu nhất?

Phương án B là tối ưu nhất vì nó hội tụ đầy đủ các yếu tố của một prompt chất lượng:

* **Có vai trò rõ ràng** → định hướng phong cách xử lý như một Java Senior Developer.
* **Có mục tiêu cụ thể** → refactor nested if-else thành **guard clauses**.
* **Có ngữ cảnh đúng bài toán** → class `DiscountService`, logic chiết khấu cũ, mã nguồn khó bảo trì.
* **Có ràng buộc chặt chẽ** → giữ nguyên nghiệp vụ, không đổi input/output, dùng Java 11.
* **Có định dạng đầu ra rõ ràng** → code hoàn chỉnh + giải thích ngắn bằng tiếng Việt.

Nói cách khác, phương án B không chỉ yêu cầu “sửa code”, mà còn **định nghĩa chính xác AI phải sửa cái gì, sửa theo hướng nào, được phép và không được phép thay đổi điều gì, và phải trả kết quả ra sao**. Đây chính là dấu hiệu của một prompt tối ưu.

---

# 4. Phân tích lý do loại trừ các phương án còn lại

## 4.1. Loại trừ phương án A

### Phương án A:

> **"Tái cấu trúc code Java trên để nó đẹp hơn."**

### Nhược điểm của phương án A

#### a) Mục tiêu quá mơ hồ

Cụm từ **“đẹp hơn”** rất chung chung. AI không thể biết chính xác người dùng muốn:

* đổi tên biến, tách hàm?
* tối ưu hiệu năng?
* thêm comment?
* chuyển sang `switch`?
* dùng polymorphism?
* hay refactor sang **guard clauses**?

Vì mục tiêu không rõ, AI rất dễ tạo ra đầu ra **không đúng trọng tâm đề bài**.

---

#### b) Không chỉ ra kỹ thuật cần áp dụng

Đề bài yêu cầu refactor theo **guard clauses / return sớm**, nhưng phương án A không hề nhắc đến điều đó. AI có thể chọn một hướng refactor khác hoàn toàn, ví dụ:

* chỉ format lại code;
* gộp điều kiện if;
* đổi sang ternary operator;
* tạo helper method;
* hoặc dùng switch expression.

Như vậy dù kết quả “đẹp hơn” theo nghĩa nào đó, nó vẫn có thể **không đạt yêu cầu bài tập**.

---

#### c) Không có ràng buộc bảo toàn nghiệp vụ

Phương án A không nhấn mạnh việc **giữ nguyên logic chiết khấu**. Đây là rủi ro lớn vì AI có thể:

* viết lại logic theo suy đoán riêng;
* vô tình thay đổi điều kiện giảm giá;
* thay đổi trường hợp trả về `0`;
* sửa cấu trúc nhưng làm sai kết quả tính toán.

Trong bài toán refactor nghiệp vụ, thiếu ràng buộc này là một điểm yếu nghiêm trọng.

---

#### d) Không có yêu cầu về định dạng đầu ra

Prompt A không yêu cầu:

* code hoàn chỉnh hay chỉ snippet;
* có giải thích hay không;
* ngôn ngữ trả lời là gì;
* phiên bản Java nào.

Do đó đầu ra dễ thiếu nhất quán và khó dùng.

---

### Kết luận về phương án A

Phương án A quá ngắn và quá chung chung. Nó **thiếu gần như toàn bộ các thành phần quan trọng của một prompt tốt**, đặc biệt là **mục tiêu cụ thể, ràng buộc và định dạng đầu ra**. Vì vậy đây **không phải prompt tối ưu** cho bài toán refactor có yêu cầu kỹ thuật rõ ràng.

---

## 4.2. Loại trừ phương án C

### Phương án C:

> **"Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."**

### Nhược điểm của phương án C

#### a) Chọn sai hướng kỹ thuật so với bài toán

Đề bài yêu cầu refactor sang **guard clauses / return sớm**, trong khi phương án C lại ép AI dùng **Java Stream API**.

Đây là vấn đề lớn vì:

* `Stream API` phù hợp với xử lý **collection/data pipeline**;
* đoạn code bài toán chỉ là **logic điều kiện nghiệp vụ**, không liên quan đến danh sách hay luồng dữ liệu;
* cố ép dùng Stream có thể làm code trở nên **gượng ép, khó hiểu và phản Clean Code**.

Nói cách khác, prompt C đang đẩy AI đi **sai hướng so với mục tiêu đề bài**.

---

#### b) “Viết ngắn gọn nhất có thể” là tiêu chí nguy hiểm

Trong Clean Code, mục tiêu không phải là **ngắn nhất**, mà là **rõ ràng, dễ đọc, dễ bảo trì và đúng nghiệp vụ**. Nếu yêu cầu “ngắn gọn nhất có thể”, AI có thể:

* gộp quá nhiều điều kiện vào một dòng;
* viết biểu thức phức tạp để rút ngắn số dòng;
* ưu tiên độ ngắn thay vì tính dễ hiểu;
* tạo code “khéo” nhưng khó bảo trì.

Điều này đi ngược tinh thần refactor sạch và an toàn.

---

#### c) Có nguy cơ làm sai logic nghiệp vụ

Khi bị ép dùng `Stream API` hoặc tối ưu cho “ngắn nhất”, AI có thể tái diễn giải toàn bộ logic tính chiết khấu theo cách khác. Điều đó làm tăng nguy cơ:

* bỏ sót nhánh điều kiện;
* thay đổi thứ tự ưu tiên điều kiện;
* xử lý sai trường hợp `VIP` hoặc `amount > 500 / > 1000`;
* vô tình thay đổi kết quả trả về.

Với đoạn code nghiệp vụ, đây là rủi ro không nên chấp nhận.

---

#### d) Không có ràng buộc bảo toàn chữ ký hàm và phiên bản Java

So với phương án B, prompt C không nêu rõ:

* phải giữ nguyên input/output;
* phải bảo toàn nghiệp vụ;
* phải dùng Java 11;
* phải trả kết quả theo định dạng nào.

Tức là dù có vẻ “cụ thể hơn A”, nhưng C vẫn thiếu các ràng buộc quan trọng để refactor an toàn.

---

### Kết luận về phương án C

Phương án C có vẻ chi tiết hơn A, nhưng lại **định hướng sai kỹ thuật** và đưa ra tiêu chí **“ngắn nhất có thể”** dễ gây phản tác dụng. Nó có thể khiến AI sinh ra lời giải **không đúng yêu cầu guard clauses**, thậm chí làm code khó đọc hơn và tiềm ẩn lỗi logic.

---

# 5. Tổng kết cuối cùng

## Đáp án đúng: **B**

Vì phương án B là prompt duy nhất:

* **xác định rõ vai trò** của AI;
* **nêu đúng mục tiêu** refactor nested if-else thành **guard clauses**;
* **gắn đúng ngữ cảnh** bài toán `DiscountService`;
* **đặt ràng buộc chặt chẽ** để bảo toàn nghiệp vụ và tương thích Java 11;
* **chỉ rõ định dạng đầu ra** để kết quả dễ đọc, dễ sử dụng.

Trong khi đó:

* **Phương án A** quá mơ hồ, thiếu định hướng, thiếu ràng buộc.
* **Phương án C** tuy cụ thể hơn nhưng lại **lệch mục tiêu**, ép dùng `Stream API` không phù hợp và có nguy cơ làm sai logic hoặc giảm tính dễ đọc của mã nguồn.

=> Vì vậy, **phương án B là prompt tối ưu nhất cho bài toán này**.
