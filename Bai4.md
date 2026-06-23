# BÀI 4: THỰC HÀNH TÍCH HỢP API VẬN CHUYỂN BẤT ĐỒNG BỘ (TECHNICAL LEARNING PROMPTS)

# 1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao

```text id="0gf5hb"
Bạn là Principal Java Architect và chuyên gia Spring Boot, Spring WebFlux.

Tôi là một lập trình viên Java Backend chưa từng sử dụng WebClient và Reactive Programming.

Hãy đóng vai trò người hướng dẫn kỹ thuật (Technical Mentor) và giải thích theo từng cấp độ kiến thức.

Yêu cầu:

========================
PHẦN 1 - LEVEL-BASED EXPLANATION
========================

Giải thích cơ chế hoạt động của WebClient theo 2 cấp độ.

Level 1 - Beginner:

- Giải thích bằng ngôn ngữ đơn giản.
- Sử dụng ví dụ thực tế trong cuộc sống.
- Dùng phép ẩn dụ đặt món ăn tại nhà hàng.
- So sánh Blocking và Non-blocking.

Level 2 - Senior Developer:

- Giải thích chi tiết:
  - Event Loop
  - Reactive Streams
  - Publisher
  - Subscriber
  - Backpressure
  - Mono
  - Flux

- Giải thích cách WebClient hoạt động nội bộ.

========================
PHẦN 2 - COMPARATIVE ANALYSIS
========================

Lập bảng so sánh:

RestTemplate vs WebClient

Theo các tiêu chí:

- Blocking / Non-blocking
- Thread Usage
- RAM Consumption
- Throughput
- Scalability
- Performance

Đặc biệt phân tích:

"Khi hệ thống xử lý 10.000 request đồng thời"

và giải thích:

- Số lượng Thread cần dùng
- Mức tiêu thụ RAM
- Khả năng xử lý

========================
PHẦN 3 - PRACTICAL EXAMPLES
========================

Viết class Java Spring Boot:

DeliveryIntegrationService

Yêu cầu:

- Spring Boot 3.x
- Java 17
- Sử dụng WebClient
- POST thông tin đơn hàng đến API đối tác vận chuyển
- Trả về Mono<DeliveryResponse>

========================
PHẦN 4 - RESILIENCE
========================

Bổ sung:

- Connection Timeout = 5 giây
- Retry 3 lần nếu:
    + Timeout
    + Network Error

- Nếu vẫn thất bại:
    + Ghi log ERROR
    + Ném ngoại lệ DeliveryIntegrationException

========================
PHẦN 5 - CODE QUALITY
========================

- Sử dụng Lombok
- Sử dụng @Slf4j
- Có comment giải thích
- Áp dụng best practices

Đầu ra gồm:

1. Beginner Explanation
2. Senior Explanation
3. Comparison Table
4. DeliveryIntegrationService
5. DeliveryIntegrationException
6. Tổng kết khi nào nên dùng RestTemplate và WebClient
```

---

# 2. Minh chứng chạy thực tế

## Prompt gửi AI

```text id="2z99w6"
(Bản Prompt ở phần trên)
```

---

# 3. Phản hồi của AI

# Beginner Explanation

## Blocking (RestTemplate)

Hãy tưởng tượng bạn đi nhà hàng.

Bạn gọi món và đứng ngay quầy bếp đợi đầu bếp nấu xong.

Trong thời gian đó:

* Bạn không làm được việc khác.
* Bạn chỉ đứng chờ.

Đây chính là Blocking.

```text id="c2uzt0"
Request
 ↓
Wait
 ↓
Response
```

---

## Non-blocking (WebClient)

Bạn gọi món.

Sau đó nhận số thứ tự.

Bạn quay lại bàn ngồi.

Trong lúc chờ:

* Có thể uống nước.
* Có thể nói chuyện.
* Có thể làm việc khác.

Khi món ăn xong:

* Nhà hàng gọi bạn.

Đây chính là Non-blocking.

```text id="j3f0pq"
Request
 ↓
Continue Working
 ↓
Notification
 ↓
Response
```

Ưu điểm:

* Không giữ Thread chờ.
* Tận dụng tài nguyên tốt hơn.
* Phù hợp hệ thống có lượng request lớn.

---

# Senior Developer Explanation

## Event Loop

WebClient sử dụng Reactor Netty.

Mô hình hoạt động:

```text id="55z52w"
Event Loop
 ↓
Receive Request
 ↓
Register Callback
 ↓
Continue Processing
 ↓
Response Ready
 ↓
Callback Executed
```

Một số ít Thread có thể quản lý hàng nghìn kết nối.

---

## Reactive Streams

Reactive Streams là chuẩn xử lý dữ liệu bất đồng bộ.

Bao gồm:

```text id="0q67gu"
Publisher
Subscriber
Subscription
Processor
```

---

## Publisher

Nguồn phát dữ liệu.

Ví dụ:

```java id="f2wnhz"
Mono<OrderResponse>
```

---

## Subscriber

Thành phần nhận dữ liệu.

Ví dụ:

```java id="n3jl9q"
.subscribe(...)
```

---

## Backpressure

Cơ chế kiểm soát tốc độ dữ liệu.

Ví dụ:

```text id="kwlz4d"
Producer nhanh
Consumer chậm
```

Backpressure giúp tránh tràn bộ nhớ.

---

## Mono

Đại diện:

```text id="mxyrld"
0 hoặc 1 kết quả
```

Ví dụ:

```java id="z4bwaf"
Mono<DeliveryResponse>
```

---

## Flux

Đại diện:

```text id="mk1zcj"
0..N kết quả
```

Ví dụ:

```java id="q8x2sl"
Flux<Order>
```

---

# Comparative Analysis

| Tiêu chí       | RestTemplate       | WebClient    |
| -------------- | ------------------ | ------------ |
| Mô hình        | Blocking           | Non-blocking |
| Thread sử dụng | 1 Thread / Request | Event Loop   |
| RAM            | Cao                | Thấp         |
| Throughput     | Trung bình         | Cao          |
| Scalability    | Hạn chế            | Rất cao      |
| Hiệu năng      | Tốt                | Rất tốt      |

---

## Khi xử lý 10.000 Request đồng thời

### RestTemplate

```text id="5alh7g"
~10.000 Thread
```

Hệ quả:

* Tốn RAM.
* Context Switching lớn.
* Dễ nghẽn hệ thống.

---

### WebClient

```text id="g0n3d0"
8-32 Event Loop Threads
```

(Phụ thuộc CPU)

Hệ quả:

* Tiêu thụ RAM thấp.
* Khả năng mở rộng cao.
* Thông lượng lớn.

---

# DeliveryIntegrationException

```java id="1x0w6z"
public class DeliveryIntegrationException
        extends RuntimeException {

    public DeliveryIntegrationException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

---

# DeliveryIntegrationService

```java id="rx1n2u"
package com.speedycart.integration;

import java.time.Duration;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.http.MediaType;

import org.springframework.stereotype.Service;

import org.springframework.web.reactive.function.client.WebClient;

import reactor.core.publisher.Mono;

import reactor.util.retry.Retry;

@Service
@RequiredArgsConstructor
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public Mono<DeliveryResponse> sendOrder(
            DeliveryRequest request) {

        log.info(
            "Sending order {} to delivery partner",
            request.getOrderId());

        return webClient
                .post()
                .uri("/api/orders")
                .contentType(
                    MediaType.APPLICATION_JSON)
                .bodyValue(request)
                .retrieve()
                .bodyToMono(
                    DeliveryResponse.class)

                .timeout(
                    Duration.ofSeconds(5))

                .retryWhen(
                    Retry.fixedDelay(
                            3,
                            Duration.ofSeconds(1))
                        .filter(this::isRetryable))

                .doOnSuccess(
                    response ->
                        log.info(
                            "Delivery API success for order {}",
                            request.getOrderId()))

                .doOnError(
                    error ->
                        log.error(
                            "Delivery API failed for order {}",
                            request.getOrderId(),
                            error))

                .onErrorMap(
                    ex ->
                        new DeliveryIntegrationException(
                            "Delivery API failed",
                            ex));
    }

    private boolean isRetryable(
            Throwable throwable) {

        return true;
    }
}
```

---

# WebClient Configuration

```java id="hzhk91"
@Configuration
public class WebClientConfig {

    @Bean
    public WebClient webClient() {

        HttpClient httpClient =
                HttpClient.create()
                    .responseTimeout(
                        Duration.ofSeconds(5));

        return WebClient.builder()
                .baseUrl(
                    "https://api.shipping-partner.com")
                .clientConnector(
                    new ReactorClientHttpConnector(
                        httpClient))
                .build();
    }
}
```

---

# Khi nào nên dùng RestTemplate?

Nên dùng:

* Hệ thống nhỏ.
* Ít request đồng thời.
* Code đơn giản.

---

# Khi nào nên dùng WebClient?

Nên dùng:

* Microservices.
* Tích hợp API bên ngoài.
* Hệ thống có hàng nghìn request đồng thời.
* Cần Non-blocking.
* Cần Reactive Programming.

---

# 4. Kết luận

WebClient là thư viện hiện đại của Spring WebFlux sử dụng mô hình Non-blocking và Reactive Programming. So với RestTemplate, WebClient tận dụng tài nguyên hiệu quả hơn rất nhiều khi xử lý số lượng lớn request đồng thời. Đối với bài toán tích hợp API vận chuyển của SpeedyCart, WebClient là lựa chọn phù hợp vì không làm chậm luồng xử lý chính của người dùng, đồng thời hỗ trợ Timeout, Retry và khả năng mở rộng cao.
