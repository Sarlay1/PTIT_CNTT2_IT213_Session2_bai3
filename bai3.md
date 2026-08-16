# Bài 3: Phân tích Tài chính — Tính toán chi phí AI

## 1. Tính toán chi phí API hàng ngày và hàng tháng

### Dữ liệu đầu vào

Hệ thống xử lý trung bình:

- **10.000 hóa đơn/ngày**
- Mỗi hóa đơn có **1.500 input tokens**
- Mỗi hóa đơn có **500 output tokens**
- Tháng được tính là **30 ngày**

Tổng số token mỗi ngày:

```text
Input = 10.000 × 1.500
      = 15.000.000 tokens
      = 15M tokens/ngày

Output = 10.000 × 500
       = 5.000.000 tokens
       = 5M tokens/ngày
```

---

# 2. Mô hình A — Direct API (DeepSeek Chat)

### Giá

- Input: **$0.14 / 1M tokens**
- Output: **$0.28 / 1M tokens**

### Chi phí Input mỗi ngày

```text
15M × $0.14
= $2.10/ngày
```

### Chi phí Output mỗi ngày

```text
5M × $0.28
= $1.40/ngày
```

### Tổng chi phí mỗi ngày

```text
$2.10 + $1.40
= $3.50/ngày
```

### Tổng chi phí trong 30 ngày

```text
$3.50 × 30
= $105.00/tháng
```

### Kết quả Mô hình A

| Khoản mục | Tokens/ngày | Đơn giá | Chi phí/ngày |
|---|---:|---:|---:|
| Input | 15M | $0.14/M | $2.10 |
| Output | 5M | $0.28/M | $1.40 |
| **Tổng** | **20M** | | **$3.50** |

**Chi phí tháng: $105.00**

---

# 3. Mô hình B — API Aggregator (OpenRouter → Gemini 2.5 Flash)

### Giá

- Input: **$0.075 / 1M tokens**
- Output: **$0.30 / 1M tokens**

### Chi phí Input mỗi ngày

```text
15M × $0.075
= $1.125/ngày
```

### Chi phí Output mỗi ngày

```text
5M × $0.30
= $1.50/ngày
```

### Tổng chi phí mỗi ngày

```text
$1.125 + $1.50
= $2.625/ngày
```

### Tổng chi phí trong 30 ngày

```text
$2.625 × 30
= $78.75/tháng
```

### Kết quả Mô hình B trước khi tính retry

| Khoản mục | Tokens/ngày | Đơn giá | Chi phí/ngày |
|---|---:|---:|---:|
| Input | 15M | $0.075/M | $1.125 |
| Output | 5M | $0.30/M | $1.50 |
| **Tổng** | **20M** | | **$2.625** |

**Chi phí tháng: $78.75**

---

# 4. Tính chi phí thực tế của Mô hình B khi có retry

Đề bài cho:

- Tỉ lệ lỗi/mất kết nối của API Aggregator: **0.5%**
- Retry gây ra thêm khoảng **5% tổng số input tokens mỗi ngày**

Điểm quan trọng là đề bài đã quy đổi tác động của lỗi thành **5% input tokens phát sinh thêm**, vì vậy khi tính chi phí ta cộng thêm 5% vào lượng input.

### Input phát sinh do retry

Input ban đầu:

```text
15M tokens/ngày
```

Token retry phát sinh:

```text
15M × 5%
= 0.75M tokens/ngày
```

Tổng input thực tế:

```text
15M + 0.75M
= 15.75M tokens/ngày
```

### Chi phí Input sau retry

```text
15.75M × $0.075
= $1.18125/ngày
```

Chi phí Output vẫn là:

```text
5M × $0.30
= $1.50/ngày
```

### Tổng chi phí Mô hình B sau retry

```text
$1.18125 + $1.50
= $2.68125/ngày
```

### Chi phí trong 30 ngày

```text
$2.68125 × 30
= $80.4375/tháng
```

Làm tròn:

```text
≈ $80.44/tháng
```

### Kết quả Mô hình B sau retry

| Khoản mục | Tokens/ngày | Đơn giá | Chi phí/ngày |
|---|---:|---:|---:|
| Input ban đầu | 15M | $0.075/M | $1.125 |
| Input retry thêm | 0.75M | $0.075/M | $0.05625 |
| **Tổng Input** | **15.75M** | | **$1.18125** |
| Output | 5M | $0.30/M | $1.50 |
| **Tổng** | **20.75M** | | **$2.68125** |

**Chi phí tháng sau retry: ≈ $80.44**

---

# 5. So sánh chi phí hai mô hình

| Tiêu chí | Mô hình A: DeepSeek Direct | Mô hình B: OpenRouter + Gemini |
|---|---:|---:|
| Input/ngày | 15M | 15.75M sau retry |
| Output/ngày | 5M | 5M |
| Chi phí/ngày | $3.50 | $2.68125 |
| Chi phí/30 ngày | $105.00 | ≈ $80.44 |
| Chênh lệch/tháng | | **≈ $24.56 tiết kiệm** |

Mô hình B sau khi tính retry vẫn rẻ hơn:

```text
$105.00 - $80.4375
= $24.5625/tháng
```

Tỷ lệ tiết kiệm so với Mô hình A:

```text
($105 - $80.4375) / $105 × 100%
≈ 23.39%
```

Như vậy, xét riêng về chi phí API, **Mô hình B vẫn có lợi thế**, dù phải chịu thêm chi phí do retry.

---

# 6. Phân tích các yếu tố phi tài chính

Chi phí không phải là yếu tố duy nhất khi lựa chọn giữa Direct API và API Aggregator. Với một hệ thống xử lý hóa đơn lâu dài, cần đánh giá thêm kiến trúc, độ ổn định và khả năng mở rộng.

## 6.1. Vendor Lock-in

### Mô hình A — Direct API

Ứng dụng gọi trực tiếp API của DeepSeek.

Ưu điểm:

- Kiến trúc đơn giản.
- Ít phụ thuộc vào một lớp trung gian.
- Dễ kiểm soát request/response.
- Ít thành phần phải quản lý.

Nhược điểm:

- Có mức độ **vendor lock-in** cao hơn nếu ứng dụng phụ thuộc sâu vào API hoặc đặc điểm riêng của DeepSeek.
- Khi muốn chuyển sang Gemini, OpenAI hoặc model khác có thể phải thay đổi integration.

### Mô hình B — API Aggregator

Ứng dụng gọi OpenRouter thay vì gọi trực tiếp từng nhà cung cấp model.

Ưu điểm:

- Có thể chuyển đổi giữa nhiều model/provider thông qua một API trung gian.
- Giảm phụ thuộc trực tiếp vào một nhà cung cấp model.
- Có thể xây dựng kiến trúc hỗ trợ nhiều model.

Ví dụ:

```text
Application
    ↓
OpenRouter
    ↓
Gemini / Model khác
```

Nếu kiến trúc được thiết kế tốt, lớp Aggregator có thể giúp giảm chi phí chuyển đổi model về sau.

Nhược điểm:

- Xuất hiện sự phụ thuộc mới vào chính Aggregator.
- Nếu OpenRouter thay đổi API, pricing hoặc chính sách, hệ thống cũng có thể bị ảnh hưởng.

**Đánh giá:** Aggregator có thể giảm vendor lock-in ở tầng model nhưng lại tạo thêm dependency vào tầng trung gian.

---

# 7. Latency

### Mô hình A

```text
Application → DeepSeek API
```

Có ít một lớp mạng trung gian hơn.

Do đó về mặt kiến trúc, Direct API có tiềm năng:

- Latency thấp hơn.
- Đường đi request đơn giản hơn.
- Dễ đo và tối ưu latency.

### Mô hình B

```text
Application → OpenRouter → Gemini
```

Request phải đi qua thêm một lớp trung gian.

Điều này có thể tạo thêm:

- Network overhead.
- Thời gian routing.
- Thời gian xử lý tại Aggregator.

Tuy nhiên, latency thực tế còn phụ thuộc vào vị trí server, tải hệ thống, model và chất lượng mạng. Vì vậy không nên kết luận rằng Aggregator luôn chậm hơn chỉ dựa trên số lượng hop.

**Đánh giá:** Nếu hệ thống yêu cầu phản hồi cực nhanh và latency ổn định, Direct API có thể có lợi thế về kiến trúc.

---

# 8. SLA và độ ổn định

### Mô hình A

Luồng xử lý:

```text
Application → DeepSeek
```

Có ít thành phần hơn nên ít điểm có thể xảy ra lỗi.

Nếu DeepSeek hoạt động ổn định, hệ thống có thể có đường đi request đơn giản và dễ giám sát.

### Mô hình B

Luồng xử lý:

```text
Application
     ↓
OpenRouter
     ↓
Gemini
```

Có ít nhất hai hệ thống bên ngoài cần hoạt động ổn định.

Có thể phát sinh lỗi từ:

- Application → OpenRouter.
- OpenRouter → Gemini.
- Gemini.
- Routing hoặc giới hạn của Aggregator.

Do đó, cần đánh giá kỹ:

- SLA của Aggregator.
- SLA của model provider.
- Rate limit.
- Cơ chế retry.
- Timeout.
- Circuit breaker.
- Fallback model.

Một kiến trúc production nên có cơ chế:

```text
Request
   ↓
API Aggregator
   ↓
Lỗi?
 ┌─┴─┐
Không Có
 ↓    ↓
Kết quả Retry/Fallback
```

Không nên retry vô hạn vì có thể làm tăng chi phí và gây quá tải.

---

# 9. Bảo mật và dữ liệu hóa đơn

Đây là yếu tố đặc biệt quan trọng với hệ thống phân tích hóa đơn.

Nếu sử dụng Aggregator:

```text
Hóa đơn
   ↓
Application
   ↓
OpenRouter
   ↓
Gemini
```

Dữ liệu hóa đơn đi qua thêm một bên trung gian.

Do đó cần kiểm tra:

- Chính sách lưu trữ dữ liệu.
- Chính sách sử dụng dữ liệu để huấn luyện.
- Mã hóa dữ liệu khi truyền.
- Chính sách bảo mật.
- Quy định về dữ liệu nhạy cảm.
- Khả năng đáp ứng yêu cầu compliance của doanh nghiệp.

Nếu hóa đơn chứa thông tin nhạy cảm, đây có thể là yếu tố quan trọng hơn chênh lệch vài chục USD mỗi tháng.

---

# 10. Khả năng mở rộng và dự phòng

Mô hình B có lợi thế nếu doanh nghiệp muốn sử dụng nhiều model:

```text
                 ┌→ Gemini
Application → OpenRouter
                 ├→ Model B
                 └→ Model C
```

Có thể thiết kế fallback:

```text
Primary Model
     ↓ lỗi
Secondary Model
     ↓ lỗi
Local/Fallback Model
```

Điều này có thể tăng khả năng chịu lỗi.

Tuy nhiên, kiến trúc càng nhiều tầng thì việc giám sát và debug càng phức tạp.

---

# 11. Quyết định kiến trúc

Nếu chỉ xét **chi phí**, Mô hình B tốt hơn:

```text
DeepSeek Direct:
$105.00/tháng

OpenRouter + Gemini sau retry:
≈ $80.44/tháng
```

Tiết kiệm khoảng:

```text
≈ $24.56/tháng
≈ 23.39%
```

Tuy nhiên, với một hệ thống production lâu dài, không nên lựa chọn chỉ dựa trên giá.

### Có thể ưu tiên Mô hình A nếu:

- Yêu cầu latency thấp và ổn định.
- Muốn kiến trúc đơn giản.
- Muốn giảm số lượng dependency bên ngoài.
- SLA của DeepSeek đáp ứng yêu cầu.
- Dữ liệu hóa đơn cần hạn chế đi qua bên trung gian.
- Hệ thống chỉ cần sử dụng một model/provider.

### Có thể ưu tiên Mô hình B nếu:

- Muốn linh hoạt chuyển đổi model.
- Muốn giảm vendor lock-in ở tầng model.
- Giá API là yếu tố quan trọng.
- Aggregator có SLA và độ ổn định đáp ứng yêu cầu.
- Cần khả năng routing/fallback giữa nhiều model.
- Chính sách bảo mật và dữ liệu của Aggregator phù hợp với doanh nghiệp.

---

# 12. Kết luận

Với dữ liệu của bài toán, chi phí cơ bản của Mô hình A là:

```text
$3.50/ngày
$105.00/30 ngày
```

Mô hình B trước retry:

```text
$2.625/ngày
$78.75/30 ngày
```

Sau khi tính thêm 5% input tokens do retry:

```text
$2.68125/ngày
≈ $80.44/30 ngày
```

Như vậy Mô hình B vẫn tiết kiệm khoảng:

```text
$105 - $80.44
≈ $24.56/tháng
```

tương đương khoảng **23.39%** so với Mô hình A.

Tuy nhiên, quyết định cuối cùng cần cân nhắc cả **Vendor lock-in, latency, SLA, độ ổn định, bảo mật dữ liệu và khả năng fallback**.

**=> Nếu ưu tiên tính linh hoạt, khả năng chuyển đổi model và chi phí thấp, có thể chọn Mô hình B. Nếu hệ thống yêu cầu kiến trúc đơn giản, latency ổn định, kiểm soát dữ liệu và giảm dependency trung gian, Mô hình A có thể phù hợp hơn.**

Đối với hệ thống R-Logistics triển khai lâu dài, lựa chọn hợp lý là **thiết kế abstraction layer trong ứng dụng để có thể thay đổi provider**, đồng thời đánh giá SLA và chính sách dữ liệu trước khi quyết định sử dụng Aggregator làm dependency chính.
