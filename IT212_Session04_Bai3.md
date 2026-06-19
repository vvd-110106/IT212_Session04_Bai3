# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

### 1. Tại sao prompt thô ("Mã này bị lỗi gì?") dễ thất bại?
* **Thiếu mục tiêu kiểm định:** AI thường mặc định kiểm tra lỗi cú pháp. Nếu code biên dịch thành công, nó sẽ báo "Code không có lỗi" (nghĩa là không có lỗi syntax).
* **Thiếu ca kiểm thử (Test Case):** Khi không được cung cấp dữ liệu đầu vào cụ thể, AI không thực hiện việc "chạy thử" (Mental Tracing) trong đầu. Với mảng `{1, 2, 3, 4}`, logic của AI có thể lướt qua nhanh và không nhận ra sự cố `arr[i] == arr[i]` tại vòng lặp đầu tiên.
* **Tư duy lười biếng:** Prompt không yêu cầu phân tích độ phức tạp thuật toán, khiến AI không chủ động nhìn thấy vấn đề hiệu năng của vòng lặp lồng nhau $O(N^2)$.

### 2. Nội dung Prompt tối ưu mới
"Bạn hãy đóng vai là một Code Auditor chuyên nghiệp. Tôi có đoạn code Java tìm phần tử trùng lặp, nhưng nó đang hoạt động sai: với mảng {1, 2, 3, 4}, nó trả về 1 thay vì null.

[Mã nguồn]:
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) { // Lỗi logic ở đây
                if (arr[i] == arr[j]) return arr[i];
            }
        }
        return null;
    }
}

Nhiệm vụ của bạn:
1. Phân tích tại sao với vòng lặp trên, hàm luôn trả về phần tử đầu tiên.
2. Tối ưu lại thuật toán bằng cấu trúc dữ liệu `HashSet` để đạt độ phức tạp O(N).
3. Đưa ra mã nguồn Java hoàn chỉnh và giải thích ngắn gọn cách `HashSet` giúp giải quyết bài toán này."

### 3. Minh chứng thực nghiệm (Kết quả tối ưu)



#### Phân tích lỗi (Root Cause)
Vòng lặp trong bắt đầu từ `int j = i`, dẫn đến lần lặp đầu tiên luôn so sánh `arr[0] == arr[0]`. Điều kiện này luôn đúng, khiến hàm return ngay lập tức mà chưa bao giờ thực sự kiểm tra sự trùng lặp với các phần tử phía sau.

#### Mã nguồn Java đã tối ưu (Sử dụng HashSet - O(N))
```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {
    /**
     * Tìm phần tử trùng lặp đầu tiên bằng HashSet.
     * Độ phức tạp thời gian: O(N)
     * Độ phức tạp không gian: O(N)
     */
    public static Integer findDuplicate(int[] arr) {
        if (arr == null) return null;
        
        Set<Integer> seenElements = new HashSet<>();
        
        for (int num : arr) {
            // Nếu add trả về false, nghĩa là phần tử đã tồn tại trong Set
            if (!seenElements.add(num)) {
                return num;
            }
        }
        return null;
    }
}