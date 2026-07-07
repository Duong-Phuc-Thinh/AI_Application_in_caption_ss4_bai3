# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## 1. Phân tích lý do Prompt thô dễ bỏ sót lỗi

Prompt:

**“Mã này bị lỗi gì?”**

là một Prompt quá chung chung nên AI có thể chỉ kiểm tra các lỗi dễ nhận thấy như:

* Lỗi cú pháp.
* Lỗi biên dịch.
* Thiếu import.
* Sai kiểu dữ liệu.
* Exception khi chạy.

Trong khi đó, đoạn code trên:

* Hoàn toàn đúng cú pháp Java.
* Có thể biên dịch bình thường.
* Không tạo cảnh báo compile rõ ràng.
* Không nhất thiết phát sinh exception.

Vì vậy, nếu không được yêu cầu phân tích luồng thực thi hoặc kiểm tra bằng ca kiểm thử cụ thể, AI có thể bỏ sót lỗi logic.

Lỗi nằm ở vòng lặp bên trong:

```java
for (int j = i; j < arr.length; j++)
```

Do `j` bắt đầu bằng `i`, ngay lần so sánh đầu tiên sẽ xảy ra:

```java
arr[i] == arr[j]
```

tương đương:

```java
arr[i] == arr[i]
```

Điều kiện này luôn đúng. Vì vậy, khi `i = 0` và `j = 0`, hàm lập tức:

```java
return arr[0];
```

mà chưa thực sự kiểm tra phần tử trùng lặp nào.

Ví dụ với mảng:

```java
{1, 2, 3, 4}
```

Mảng hoàn toàn không có phần tử trùng, nhưng chương trình vẫn trả về:

```text
1
```

### Vì sao Prompt thô thất bại?

* **Thiếu vai trò:** Không yêu cầu AI đóng vai Code Auditor.
* **Mục tiêu không rõ:** Không bắt buộc tìm lỗi logic vòng lặp.
* **Thiếu ngữ cảnh:** Không mô tả hành vi mong muốn của hàm.
* **Thiếu ca kiểm thử:** Không có phản ví dụ để chứng minh kết quả sai.
* **Thiếu ràng buộc:** Không yêu cầu tối ưu hiệu năng.
* **Thiếu định dạng đầu ra:** Không yêu cầu phân tích, sửa code và giải thích độ phức tạp.

Do đó, AI dễ chỉ trả lời rằng code “chạy được” hoặc đưa ra nhận xét chung chung.

---

## 2. Nội dung Prompt tối ưu mới

“Bạn hãy đóng vai một **Code Auditor chuyên nghiệp về Java**, có khả năng đọc luồng thực thi, phát hiện lỗi logic tinh vi và đánh giá độ phức tạp thuật toán.

### Mục tiêu

Hãy kiểm tra đoạn mã Java bên dưới dùng để tìm phần tử trùng lặp đầu tiên trong mảng số nguyên. Không chỉ kiểm tra cú pháp mà phải mô phỏng luồng thực thi để xác định nguyên nhân khiến hàm trả về kết quả sai.

### Ngữ cảnh

Hàm mong muốn:

* Trả về phần tử đầu tiên được phát hiện là trùng lặp.
* Nếu không có phần tử trùng lặp, trả về `null`.

Mã nguồn hiện tại:

```java
public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }

        return null;
    }
}
```

### Ca kiểm thử bắt buộc

Hãy mô phỏng cụ thể với đầu vào:

```java
int[] arr = {1, 2, 3, 4};
```

Kết quả đúng phải là:

```text
null
```

vì không có phần tử trùng lặp.

Tuy nhiên, code hiện tại lại trả về:

```text
1
```

Hãy giải thích chính xác tại sao.

### Ràng buộc

1. Phải xác định lỗi logic liên quan đến giá trị khởi tạo của biến `j`.
2. Phải giải thích tại sao `arr[i] == arr[i]` luôn đúng.
3. Không chỉ sửa bằng cách thay `j = i` thành `j = i + 1`.
4. Hãy viết lại thuật toán bằng cấu trúc dữ liệu `HashSet`.
5. Mục tiêu tối ưu độ phức tạp từ `O(N²)` xuống trung bình `O(N)`.
6. Nếu mảng là `null` hoặc có ít hơn 2 phần tử, trả về `null`.
7. Mã nguồn phải hoàn chỉnh, sạch, dễ đọc và tương thích Java 11 trở lên.
8. Có chú thích tiếng Việt tại các bước logic quan trọng.

### Định dạng đầu ra

Trình bày theo thứ tự:

1. Lỗi logic được phát hiện.
2. Mô phỏng ca kiểm thử `{1, 2, 3, 4}`.
3. Giải thích cách tối ưu bằng `HashSet`.
4. Mã nguồn Java hoàn chỉnh đã sửa trong khối code Markdown.”

---

## 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    /**
     * Tìm phần tử đầu tiên được phát hiện là trùng lặp trong mảng.
     *
     * @param arr mảng số nguyên cần kiểm tra
     * @return phần tử trùng lặp đầu tiên; trả về null nếu không có
     */
    public static Integer findDuplicate(int[] arr) {

        // Kiểm tra trường hợp mảng null hoặc không đủ phần tử để có trùng lặp
        if (arr == null || arr.length < 2) {
            return null;
        }

        // HashSet lưu các phần tử đã xuất hiện trước đó
        Set<Integer> seen = new HashSet<>();

        // Duyệt mảng từ trái sang phải
        for (int num : arr) {

            // add() trả về false nếu phần tử đã tồn tại trong Set
            // Khi đó, num chính là phần tử trùng lặp đầu tiên được phát hiện
            if (!seen.add(num)) {
                return num;
            }
        }

        // Không tìm thấy phần tử trùng lặp
        return null;
    }
}
```

---

## 4. Giải thích cách hoạt động của HashSet

Giả sử đầu vào:

```java
{1, 2, 3, 2, 4}
```

Quá trình xử lý:

| Phần tử đang xét | HashSet trước khi thêm | Kết quả                 |
| ---------------- | ---------------------- | ----------------------- |
| 1                | `{}`                   | Thêm 1                  |
| 2                | `{1}`                  | Thêm 2                  |
| 3                | `{1, 2}`               | Thêm 3                  |
| 2                | `{1, 2, 3}`            | 2 đã tồn tại → trả về 2 |

Kết quả:

```text
2
```

Với mảng:

```java
{1, 2, 3, 4}
```

mọi phần tử đều được thêm thành công vào `HashSet`, nên hàm trả về:

```text
null
```

---

## 5. So sánh độ phức tạp

### Thuật toán vòng lặp lồng nhau

Hai vòng lặp có thể phải duyệt nhiều cặp phần tử:

```text
O(N²)
```

Khi số lượng phần tử tăng lớn, thời gian xử lý tăng nhanh.

### Thuật toán dùng HashSet

Mỗi phần tử chỉ cần duyệt một lần. Thao tác kiểm tra và thêm phần tử vào `HashSet` có độ phức tạp trung bình gần:

```text
O(1)
```

Do đó, tổng độ phức tạp trung bình là:

```text
O(N)
```

Đổi lại, thuật toán cần thêm bộ nhớ phụ khoảng:

```text
O(N)
```

---

## 6. Kết luận

Prompt tối ưu hiệu quả hơn vì buộc AI thực hiện đầy đủ quá trình:

**Đọc code → mô phỏng luồng chạy → dùng ca kiểm thử phản ví dụ → xác định lỗi logic → sửa thuật toán → tối ưu hiệu năng.**

Cấu trúc Prompt cũng thể hiện rõ:

| Thành phần    | Nội dung                                                       |
| ------------- | -------------------------------------------------------------- |
| **Vai trò**   | Code Auditor chuyên nghiệp về Java                             |
| **Mục tiêu**  | Phát hiện lỗi logic và sửa hàm tìm phần tử trùng               |
| **Ngữ cảnh**  | Code hiện tại, hành vi mong muốn, ca kiểm thử cụ thể           |
| **Ràng buộc** | Dùng `HashSet`, xử lý `null`, tối ưu `O(N²)` → `O(N)`          |
| **Định dạng** | Phân tích lỗi → trace test case → giải thích → code hoàn chỉnh |

**Kết luận cuối cùng:** Prompt mới tốt hơn vì không để AI chỉ kiểm tra cú pháp, mà buộc AI chứng minh lỗi bằng luồng thực thi thực tế và đưa ra giải pháp tối ưu bằng `HashSet`.
