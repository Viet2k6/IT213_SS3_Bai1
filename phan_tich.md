# BÀI 1: TỐI ƯU PROMPT — NGĂN LỖI ĐỊNH DẠNG BEANOUTPUTCONVERTER

## 1. Phân tích vấn đề

Trong ứng dụng Java sử dụng Spring AI, `BeanOutputConverter` được dùng để chuyển đổi kết quả do mô hình AI trả về thành đối tượng Java.

Phương thức `getFormatInstructions()` cung cấp hướng dẫn về cấu trúc JSON mà mô hình cần tuân theo. Tuy nhiên, mô hình AI vẫn có thể tự động thêm Markdown code fence hoặc các câu giải thích vào kết quả.

Ví dụ kết quả không mong muốn:

````text
Dưới đây là kết quả:

```json
{"customerName":"Nguyễn Văn An","phoneNumber":"0987654321"}
````

````

Kết quả trên không còn là chuỗi JSON thuần. Khi dữ liệu được truyền trực tiếp vào quá trình deserialize, nội dung dư thừa có thể khiến Jackson không phân tích được JSON và gây lỗi cho ứng dụng.

Do đó, Prompt cần có các ràng buộc rõ ràng và mạnh để yêu cầu mô hình chỉ trả về một JSON object hợp lệ.

---

## 2. Prompt nâng cao

```text
VAI TRÒ:
Bạn là một hệ thống trích xuất dữ liệu có cấu trúc. Nhiệm vụ của bạn là phân tích nội dung email và trả về dữ liệu JSON để một ứng dụng Java xử lý tự động.

MỤC TIÊU:
Từ email được cung cấp, hãy trích xuất chính xác:
- Tên khách hàng.
- Số điện thoại của khách hàng.

NGỮ CẢNH:
Kết quả của bạn sẽ được truyền trực tiếp vào BeanOutputConverter và Jackson để deserialize thành Java Object.
Do đó, đầu ra bắt buộc phải là một JSON object hợp lệ và tuân thủ chính xác schema được cung cấp.

EMAIL CẦN PHÂN TÍCH:
{email}

RÀNG BUỘC NGHIÊM NGẶT:
1. Chỉ trả về duy nhất một JSON object hợp lệ.
2. Không được thêm lời chào, lời giải thích, nhận xét, mô tả hoặc kết luận.
3. Không được sử dụng Markdown.
4. Tuyệt đối không bao JSON trong Markdown code fence.
5. Không được sử dụng ```json hoặc ``` trong phản hồi.
6. Không được thêm bất kỳ nội dung nào trước dấu { mở đầu.
7. Không được thêm bất kỳ nội dung nào sau dấu } kết thúc.
8. Không tự ý thêm field ngoài các field được quy định trong format instructions.
9. Tên field, kiểu dữ liệu và cấu trúc phải tuân thủ chính xác format instructions.
10. Không được tự suy đoán hoặc tạo dữ liệu không tồn tại trong email.
11. Kết quả phải có thể được Jackson deserialize trực tiếp mà không cần loại bỏ hoặc xử lý thêm nội dung.
12. Ký tự đầu tiên của phản hồi phải là {.
13. Ký tự cuối cùng của phản hồi phải là }.

ĐỊNH DẠNG ĐẦU RA:
Tuân thủ chính xác hướng dẫn định dạng sau:

{formatInstructions}

QUY TẮC CUỐI CÙNG:
Chỉ xuất JSON thuần.
Không Markdown.
Không code fence.
Không giải thích.
Không có bất kỳ nội dung nào trước hoặc sau JSON.
````

---

## 3. Các ràng buộc chống Markdown và lời thừa

Các ràng buộc quan trọng được sử dụng trong Prompt gồm:

* **Chỉ trả về một JSON object:** Ngăn mô hình tạo nhiều kết quả hoặc thêm nội dung không cần thiết.
* **Không sử dụng Markdown:** Ngăn mô hình định dạng kết quả theo Markdown.
* **Không sử dụng code fence:** Ngăn kết quả bị bao bởi ` ```json ` và ` ``` `.
* **Không có nội dung trước ****`{`****:** Ngăn các câu như "Dưới đây là kết quả:".
* **Không có nội dung sau ****`}`****:** Ngăn mô hình thêm giải thích hoặc kết luận.
* **Không tự ý thêm field:** Giữ JSON đúng với schema mà `BeanOutputConverter` yêu cầu.
* **Ký tự đầu tiên phải là ****`{`**** và ký tự cuối cùng phải là ****`}`****:** Tăng mức độ ràng buộc về cấu trúc đầu ra.
* **Jackson phải deserialize trực tiếp:** Nhấn mạnh cho mô hình biết rằng kết quả không được phép chứa dữ liệu thừa.

Việc lặp lại các yêu cầu quan trọng ở cuối Prompt cũng giúp tăng khả năng mô hình tuân thủ định dạng, đặc biệt đối với các mô hình nhỏ chạy local.

---

## 4. Minh chứng chạy thực tế trên AI (Qwen)

Để minh chứng tính hiệu quả của các ràng buộc, Prompt trên đã được chạy thực tế trên mô hình Qwen. Dưới đây là dữ liệu đầu vào và đầu ra thực tế:

### 4.1. Prompt thực tế gửi cho AI (Qwen)

````text
VAI TRÒ:
Bạn là một hệ thống trích xuất dữ liệu có cấu trúc. Nhiệm vụ của bạn là phân tích nội dung email và trả về dữ liệu JSON để một ứng dụng Java xử lý tự động.

MỤC TIÊU:
Từ email được cung cấp, hãy trích xuất chính xác:
- Tên khách hàng.
- Số điện thoại của khách hàng.

NGỮ CẢNH:
Kết quả của bạn sẽ được truyền trực tiếp vào BeanOutputConverter và Jackson để deserialize thành Java Object.
Do đó, đầu ra bắt buộc phải là một JSON object hợp lệ.

EMAIL CẦN PHÂN TÍCH:
Xin chào, tôi là Nguyễn Văn An. Tôi muốn được tư vấn thêm về sản phẩm. Số điện thoại của tôi là 0987654321. Xin cảm ơn.

RÀNG BUỘC NGHIÊM NGẶT:
1. Chỉ trả về duy nhất một JSON object hợp lệ.
2. Không được thêm lời chào, lời giải thích, nhận xét hoặc kết luận.
3. Không sử dụng Markdown.
4. Không bao JSON trong Markdown code fence.
5. Không sử dụng ```json hoặc ```.
6. Không có nội dung trước dấu {.
7. Không có nội dung sau dấu }.
8. Không tự ý thêm field.
9. Kết quả phải có thể được Jackson deserialize trực tiếp.
10. Ký tự đầu tiên phải là {.
11. Ký tự cuối cùng phải là }.

ĐỊNH DẠNG ĐẦU RA:
{
  "type": "object",
  "properties": {
    "customerName": {
      "type": "string"
    },
    "phoneNumber": {
      "type": "string"
    }
  }
}

QUY TẮC CUỐI CÙNG:
Chỉ xuất JSON thuần.
Không Markdown.
Không code fence.
Không giải thích.
Không có bất kỳ nội dung nào trước hoặc sau JSON.
````

### 4.2. Kết quả phản hồi thực tế từ Qwen

```text
{"customerName": "Nguyễn Văn An", "phoneNumber": "0987654321"}
```

Kết quả trả về hoàn toàn là JSON thuần, không chứa Markdown code fence, không có lời chào, lời giải thích hay bất kỳ nội dung dư thừa nào trước và sau JSON.

Do đó, chuỗi kết quả này có thể được đưa trực tiếp vào `BeanOutputConverter` để thực hiện quá trình chuyển đổi sang Java Object một cách an toàn mà không sợ lỗi phân tích (parse error) từ thư viện Jackson.

---

## 5. Kết luận

Prompt được thiết kế theo cấu trúc gồm Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc nghiêm ngặt và Định dạng đầu ra. Các ràng buộc được nhấn mạnh nhằm hạn chế mô hình tự động thêm Markdown code fence hoặc lời giải thích vào kết quả.

Đặc biệt, việc yêu cầu phản hồi bắt đầu bằng `{`, kết thúc bằng `}`, không sử dụng Markdown và không có nội dung ngoài JSON giúp đầu ra phù hợp hơn với quá trình deserialize của `BeanOutputConverter` và Jackson.
