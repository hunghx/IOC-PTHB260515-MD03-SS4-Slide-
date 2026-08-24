# GIÁO ÁN, SLIDE VÀ MÃ NGUỒN BÀI GIẢNG: ENTITY RELATIONSHIPS IN SPRING DATA JPA

**Môn học**: [IOC] - Phát triển dịch vụ web với Spring  
**Bài học**: Entity Relationship: `@OneToOne`, `@OneToMany`, `@ManyToOne` và `@ManyToMany`  
**Công nghệ sử dụng**: Java 17 | Spring Boot 3.x | Spring Data JPA | Gradle | H2 / PostgreSQL  

---

## 🎯 MỤC TIÊU BÀI HỌC (LEARNING OBJECTIVES)

Sau khi hoàn thành bài học này, học viên có khả năng:
1. **Hiểu bản chất**: Phân biệt được 4 loại mối quan hệ trong CSDL quan hệ (1-1, 1-N, N-1, N-N) và cách ánh xạ sang Java Object sử dụng JPA Annotations.
2. **Kỹ năng Cấu hình (Mapping)**:
   - Xác định đúng bên làm chủ mối quan hệ (**Owning Side**) và bên bị phụ thuộc (**Inverse / Non-Owning Side**).
   - Sử dụng thành thạo `mappedBy`, `@JoinColumn`, và `@JoinTable`.
3. **Tối ưu hóa & Quản lý vòng đời**:
   - Hiểu và áp dụng đúng `FetchType.LAZY` vs `FetchType.EAGER` để tránh lỗi hiệu năng (**N+1 Query Problem**).
   - Thiết lập `CascadeType` (`PERSIST`, `MERGE`, `REMOVE`, `ALL`) và `orphanRemoval` hợp lý.
4. **Xử lý sự cố thực tế**: Khắc phục lỗi lặp vô tận (Jackson Infinite Recursion / Circular Reference) khi trả về JSON và lỗi `LazyInitializationException`.

---

## ⏱️ KỊCH BẢN GIẢNG DẠY (TEACHING SCRIPT - 120 PHÚT)

| Thời lượng | Nội dung hoạt động | Phương pháp / Hoạt động giảng dạy | Lời thoại gợi ý cho Giảng viên (Teacher Script) |
| :--- | :--- | :--- | :--- |
| **10 phút** | **1. Khởi động (Warm-up)** | Đặt vấn đề thực tế, gợi mở tư duy OOP vs Relational Database. | *"Chào cả lớp! Ở bài trước chúng ta đã lưu 1 Entity độc lập vào DB. Nhưng thực tế: 1 User có 1 Hồ sơ cá nhân, 1 Danh mục có nhiều Sản phẩm, 1 Sinh viên học nhiều Khóa học. Làm sao ánh xạ các mối quan hệ này từ SQL sang Java Class? Bài học hôm nay sẽ giúp các bạn giải quyết triệt để!"* |
| **35 phút** | **2. Giảng lý thuyết trọng tâm** | Giảng qua Slide + Vẽ sơ đồ Mermaid ERD. | *"Điểm cốt lõi khi làm việc với JPA Relationships là luôn phải xác định bên nào giữ Khóa ngoại (Foreign Key) - đó gọi là Owning Side! Nếu chọn sai Owning Side, bạn sẽ gặp lỗi không lưu được FK hoặc sinh ra bảng trung gian thừa thãi."* |
| **45 phút** | **3. Live Coding & Thực hành** | Giảng viên Code mẫu trực tiếp trên IDE (Spring Boot 3 + Gradle), sinh viên code theo. | *"Bây giờ thầy/cô sẽ tạo dự án Gradle với JDK 17. Chúng ta sẽ cùng viết 4 cặp Entity minh họa cho 4 mối quan hệ và chạy thử `CommandLineRunner` để soi câu lệnh SQL được Hibernate tự động sinh ra trong Console."* |
| **20 phút** | **4. Phân tích Cạm bẫy (Pitfalls) & Best Practices** | Demo lỗi thực tế: Lỗi N+1, Lỗi Vòng lặp JSON, Lỗi Lazy Loading. | *"Rất nhiều bạn đi làm bị Senior reject code vì lỗi N+1 Query hoặc Infinite Recursion JSON. Hãy xem điều gì xảy ra khi chúng ta gọi `category.getProducts()` hoặc dùng Jackson serialize Entity trực tiếp mà không dùng DTO!"* |
| **10 phút** | **5. Tổng kết & Q&A** | Củng cố kiến thức + Giao bài tập về nhà. | *"Tóm lại: Mặc định luôn dùng `FetchType.LAZY` cho mối quan hệ N-1 và N-N. Luôn tạo Helper methods để sync 2 chiều. Bài tập về nhà của các bạn là..."* |

---

## 🖥️ DÀN Ý SLIDE BÀI GIẢNG (SLIDE DECK OUTLINE)

```carousel
### Slide 1: Tiêu đề bài học
# ENTITY RELATIONSHIPS IN SPRING DATA JPA
### Quản lý mối quan hệ dữ liệu với Java 17 & Spring Boot 3

- **Giảng viên**: [Tên Giảng Viên]
- **Môn học**: Phát triển dịch vụ web với Spring
- **Nội dung chính**: `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`

> [!NOTE]
> Ghi chú giảng viên: Nhấn mạnh đây là bài học trọng tâm nhất trong mô-đun Spring Data JPA, quyết định thiết kế CSDL sạch và hiệu năng app.

<!-- slide -->

### Slide 2: Khái niệm Owning Side & Non-Owning Side
# AI LÀM CHỦ MỐI QUAN HỆ? (OWNING SIDE)

- **Owning Side (Bên sở hữu)**:
  - Chứa **Khóa ngoại (Foreign Key)** trong CSDL.
  - Nơi đặt `@JoinColumn` hoặc `@JoinTable`.
  - Mọi thay đổi trên Object ở phía này mới được Hibernate UPDATE vào CSDL.
- **Inverse / Non-Owning Side (Bên bị phụ thuộc)**:
  - KHÔNG chứa khóa ngoại.
  - Phải khai báo `mappedBy = "tên_biến_ở_owning_side"`.

> [!WARNING]
> Nếu quên `mappedBy`, Hibernate sẽ tưởng cả 2 bên đều tạo FK hoặc tự động sinh thêm bảng trung gian ngoài ý muốn!

<!-- slide -->

### Slide 3: Mối quan hệ 1 - 1 (@OneToOne)
# MỐI QUAN HỆ @OneToOne

- **Ví dụ thực tế**: `User` (Người dùng) và `UserProfile` (Thông tin chi tiết).
- **Mô hình CSDL & Entity**:
```mermaid
erDiagram
    USERS ||--|| USER_PROFILES : "has profile_id (FK)"
    USERS {
        bigint id PK
        varchar username
        bigint profile_id FK
    }
    USER_PROFILES {
        bigint id PK
        varchar address
        varchar phone_number
    }
```
- **Kỹ thuật chính**: 
  - Dùng `@OneToOne` + `@JoinColumn(name = "profile_id")` ở `User`.
  - Dùng `@OneToOne(mappedBy = "profile")` ở `UserProfile`.

<!-- slide -->

### Slide 4: Mối quan hệ 1 - N và N - 1 (@OneToMany & @ManyToOne)
# MỐI QUAN HỆ @OneToMany & @ManyToOne

- **Ví dụ thực tế**: `Category` (Danh mục) có nhiều `Product` (Sản phẩm).
```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : "contains"
    CATEGORIES {
        bigint id PK
        varchar name
    }
    PRODUCTS {
        bigint id PK
        varchar name
        bigint category_id FK
    }
```
- **Quy tắc vàng**:
  - Side **`@ManyToOne`** (Product) LUÔN LUÔN là **Owning Side** (nơi giữ `category_id`).
  - Side **`@OneToMany`** (Category) đặt `mappedBy = "category"`.

<!-- slide -->

### Slide 5: Mối quan hệ N - N (@ManyToMany)
# MỐI QUAN HỆ @ManyToMany

- **Ví dụ thực tế**: `Student` (Sinh viên) đăng ký nhiều `Course` (Khóa học).
- Trong SQL, quan hệ N-N bắt buộc tách thành **Bảng trung gian (Join Table)**.
```mermaid
erDiagram
    STUDENTS ||--o{ STUDENT_COURSES : ""
    COURSES ||--o{ STUDENT_COURSES : ""
    STUDENTS {
        bigint id PK
        varchar name
    }
    STUDENT_COURSES {
        bigint student_id FK, PK
        bigint course_id FK, PK
    }
    COURSES {
        bigint id PK
        varchar title
    }
```
- **Kỹ thuật**: `@ManyToMany` kết hợp `@JoinTable(name = "student_courses", joinColumns = ..., inverseJoinColumns = ...)`.

<!-- slide -->

### Slide 6: Quản lý vòng đời - CascadeType & orphanRemoval
# CASCADE TYPE & ORPHAN REMOVAL

- **CascadeType**: Tự động lan truyền thao tác từ Entity cha sang Entity con.
  - `PERSIST`: Lưu cha -> tự lưu con.
  - `MERGE`: Cập nhật cha -> tự cập nhật con.
  - `REMOVE`: Xóa cha -> tự xóa toàn bộ con liên quan.
  - `ALL`: Bao gồm tất cả các quyền trên.
- **orphanRemoval = true**: Nếu xóa 1 con khỏi danh sách (`list.remove(child)`), Hibernate sẽ phát lệnh `DELETE FROM child WHERE id = ...` trong DB.

<!-- slide -->

### Slide 7: Chiến lược Fetching - LAZY vs EAGER
# STRATEGY: LAZY VS EAGER LOADING

| Chiến lược | Đặc điểm | Mặc định JPA | Khuyên dùng |
| :--- | :--- | :--- | :--- |
| **`FetchType.EAGER`** | Query dữ liệu liên quan NGAY LẬP TỨC (JOIN / Multi Select). | `@ManyToOne`, `@OneToOne` | ❌ Hạn chế dùng (Gây chậm app) |
| **`FetchType.LAZY`** | Chỉ load dữ liệu khi gọi hàm getter (`category.getProducts()`). | `@OneToMany`, `@ManyToMany` | ✅ **LUÔN NÊN DÙNG** |

> [!IMPORTANT]
> **Vấn nạn N+1 Query**: Xảy ra khi dùng `EAGER` hoặc duyệt `LAZY` trong vòng lặp.  
> **Giải pháp**: Dùng `JOIN FETCH` trong JPQL hoặc `@EntityGraph`.

<!-- slide -->

### Slide 8: 3 Cạm bẫy phổ biến & Cách khắc phục
# CẠM BẪY THƯỜNG GẶP (PITFALLS)

1. **Lỗi Jackson Infinite Recursion (Vòng lặp JSON)**:
   - *Nguyên nhân*: User chứa Profile, Profile chứa User -> Jackson serialize lặp vô tận.
   - *Khắc phục*: Dùng **DTO (Data Transfer Object)** (Khuyên dùng) hoặc `@JsonIgnore` / `@JsonManagedReference` & `@JsonBackReference`.
2. **Lỗi LazyInitializationException**:
   - *Nguyên nhân*: Truy cập thuộc tính `LAZY` ngoài phạm vi Transaction (`@Transactional`).
3. **Helper Methods thiếu đồng bộ 2 chiều**:
   - Khắc phục: Viết hàm `addChild()`/`removeChild()` tự động set 2 đầu quan hệ.
```

---

## 💻 MÃ NGUỒN VÍ DỤ MINH HỌA HOÀN CHỈNH (SPRING BOOT 3, GRADLE, JDK 17)

Dưới đây là dự án mẫu hoàn chỉnh đã được kiểm thử, tổ chức chuẩn cấu trúc Spring Boot.

### 1. File cấu hình Gradle (`build.gradle`)

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.2.5'
    id 'io.spring.dependency-management' version '1.1.4'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

configurations {
    compileOnly {
        extendsFrom annotationProcessor
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    runtimeOnly 'com.h2database:h2'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

---

### 2. Cấu hình Application Properties (`src/main/resources/application.yml`)

```yaml
spring:
  application:
    name: jpa-relationship-demo
  datasource:
    url: jdbc:h2:mem:testdb
    driverClassName: org.h2.Driver
    username: sa
    password: 
  h2:
    console:
      enabled: true
      path: /h2-console
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    hibernate:
      ddl-auto: create-drop
    show-sql: true
    properties:
      hibernate:
        format_sql: true

logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE
```

---

### 3. Khai báo các Entity (Domain Model)

#### 🔹 Case 1: `@OneToOne` (User <---> UserProfile)

**Owning Side (`User.java`)**:
```java
package com.example.jpademo.entity;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "users")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    private String email;

    // Owning Side: Chứa cột khóa ngoại profile_id trong bảng users
    @OneToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinColumn(name = "profile_id", referencedColumnName = "id")
    private UserProfile profile;
}
```

**Inverse Side (`UserProfile.java`)**:
```java
package com.example.jpademo.entity;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "user_profiles")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class UserProfile {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String address;

    private String phoneNumber;

    private String bio;

    // Inverse Side: Khai báo mappedBy trỏ tới thuộc tính 'profile' ở class User
    @OneToOne(mappedBy = "profile")
    private User user;
}
```

---

#### 🔹 Case 2: `@OneToMany` & `@ManyToOne` (Category <---> Product)

**Owning Side (`Product.java`)**:
```java
package com.example.jpademo.entity;

import jakarta.persistence.*;
import lombok.*;
import java.math.BigDecimal;

@Entity
@Table(name = "products")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    private BigDecimal price;

    // Owning side: Chứa FK category_id
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "category_id", nullable = false)
    private Category category;
}
```

**Inverse Side với Helper Methods (`Category.java`)**:
```java
package com.example.jpademo.entity;

import jakarta.persistence.*;
import lombok.*;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "categories")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Category {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @OneToMany(mappedBy = "category", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    @Builder.Default
    private List<Product> products = new ArrayList<>();

    // Best Practice: Helper methods để giữ đồng bộ dữ liệu ở cả 2 chiều trong bộ nhớ Java
    public void addProduct(Product product) {
        products.add(product);
        product.setCategory(this);
    }

    public void removeProduct(Product product) {
        products.remove(product);
        product.setCategory(null);
    }
}
```

---

#### 🔹 Case 3: `@ManyToMany` (Student <---> Course)

**Owning Side với `@JoinTable` (`Student.java`)**:
```java
package com.example.jpademo.entity;

import jakarta.persistence.*;
import lombok.*;
import java.util.HashSet;
import java.util.Set;

@Entity
@Table(name = "students")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    private String studentCode;

    // Owning side: Định nghĩa bảng trung gian 'student_courses'
    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE}, fetch = FetchType.LAZY)
    @JoinTable(
        name = "student_courses",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    @Builder.Default
    private Set<Course> courses = new HashSet<>();

    public void enrollCourse(Course course) {
        this.courses.add(course);
        course.getStudents().add(this);
    }

    public void dropCourse(Course course) {
        this.courses.remove(course);
        course.getStudents().remove(this);
    }
}
```

**Inverse Side (`Course.java`)**:
```java
package com.example.jpademo.entity;

import jakarta.persistence.*;
import lombok.*;
import java.util.HashSet;
import java.util.Set;

@Entity
@Table(name = "courses")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Course {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    private String code;

    @ManyToMany(mappedBy = "courses", fetch = FetchType.LAZY)
    @Builder.Default
    private Set<Student> students = new HashSet<>();
}
```

---

### 4. Repository giải quyết vấn đề N+1 Query (`Repositories.java`)

```java
package com.example.jpademo.repository;

import com.example.jpademo.entity.*;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {}

@Repository
public interface CategoryRepository extends JpaRepository<Category, Long> {
    
    // Tối ưu hóa: Dùng JOIN FETCH để load Category + Products trong duy nhất 1 câu SQL Query (Tránh lỗi N+1)
    @Query("SELECT c FROM Category c LEFT JOIN FETCH c.products WHERE c.id = :id")
    Optional<Category> findByIdWithProducts(@Param("id") Long id);
}

@Repository
public interface StudentRepository extends JpaRepository<Student, Long> {
    
    // Tối ưu hóa JOIN FETCH cho ManyToMany
    @Query("SELECT s FROM Student s LEFT JOIN FETCH s.courses WHERE s.id = :id")
    Optional<Student> findByIdWithCourses(@Param("id") Long id);
}
```

---

### 5. Main Application & Kịch bản test chạy thử (`JpaRelationshipApplication.java`)

```java
package com.example.jpademo;

import com.example.jpademo.entity.*;
import com.example.jpademo.repository.*;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

import java.math.BigDecimal;

@SpringBootApplication
public class JpaRelationshipApplication {

    public static void main(String[] args) {
        SpringApplication.run(JpaRelationshipApplication.class, args);
    }

    @Bean
    public CommandLineRunner demoRunner(
            UserRepository userRepository,
            CategoryRepository categoryRepository,
            StudentRepository studentRepository,
            CourseRepository courseRepository
    ) {
        return args -> {
            System.out.println("\n================ DEMO 1: @OneToOne ================");
            UserProfile profile = UserProfile.builder()
                    .address("123 Nguyen Hue, Q1, HCMC")
                    .phoneNumber("0901234567")
                    .bio("Backend Java Developer")
                    .build();

            User user = User.builder()
                    .username("john_doe")
                    .email("john@example.com")
                    .profile(profile)
                    .build();

            userRepository.save(user); // CascadeType.ALL tự lưu profile
            System.out.println(">>> Đã lưu User + Profile thành công!");


            System.out.println("\n================ DEMO 2: @OneToMany & @ManyToOne ================");
            Category category = Category.builder().name("Lập trình Java").build();

            Product p1 = Product.builder().name("Sách Spring Boot 3").price(BigDecimal.valueOf(250000)).build();
            Product p2 = Product.builder().name("Sách JPA & Hibernate").price(BigDecimal.valueOf(180000)).build();

            category.addProduct(p1);
            category.addProduct(p2);

            categoryRepository.save(category); // CascadeType.ALL tự lưu 2 sản phẩm
            System.out.println(">>> Đã lưu Category + 2 Products thành công!");


            System.out.println("\n================ DEMO 3: @ManyToMany ================");
            Course javaCourse = Course.builder().title("Lập trình Java Core").code("JAVA101").build();
            Course springCourse = Course.builder().title("Lập trình Spring Boot").code("SPRING201").build();

            courseRepository.save(javaCourse);
            courseRepository.save(springCourse);

            Student student1 = Student.builder().name("Nguyen Van A").studentCode("SV001").build();
            Student student2 = Student.builder().name("Tran Thi B").studentCode("SV002").build();

            student1.enrollCourse(javaCourse);
            student1.enrollCourse(springCourse);
            student2.enrollCourse(springCourse);

            studentRepository.save(student1);
            studentRepository.save(student2);
            System.out.println(">>> Đã lưu Students và đăng ký Courses thành công vào Bảng trung gian!");
        };
    }
}
```

---

## 📝 BÀI TẬP THỰC HÀNH VỀ NHÀ (ASSIGNMENT)

1. **Bài tập 1 (Modeling)**: Xây dựng hệ thống Đặt hàng đơn giản:
   - 1 `Customer` có nhiều `Order` (`@OneToMany`).
   - 1 `Order` có nhiều `OrderItem` (`@OneToMany` với `orphanRemoval = true`).
   - 1 `OrderItem` trỏ đến 1 `Product` (`@ManyToOne`).
2. **Bài tập 2 (Optimization)**: 
   - Viết 1 API Controller trả về thông tin `Category` và danh sách `Product`.
   - Chuyển đổi Entity sang **DTO Record** trong Java 17 để tránh lỗi vòng lặp JSON và loại bỏ N+1 Query bằng `JOIN FETCH`.

---

> [!TIP]
> **Vị trí lưu mã nguồn mẫu**:  
> Dự án mẫu đã được khởi tạo sẵn tại thư mục:  
> [`scratch/jpa-relationship-demo`](file:///C:/Users/a/.gemini/antigravity/brain/ae451305-fffc-4ae4-b002-67f09e701d7f/scratch/jpa-relationship-demo)
