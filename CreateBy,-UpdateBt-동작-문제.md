## 🛠️ **트러블슈팅 위키**

### **상황1: `@CreatedBy`, `@LastModifiedBy` 등이 작동하지 않는 문제**

---

### **문제 상황**
`BaseEntity`에 `@CreatedBy`, `@LastModifiedBy`, `@CreatedDate`, `@LastModifiedDate` 등의 애너테이션을 사용하고, `AuditingEntityListener`를 통해 자동으로 컬럼 값을 채우려고 했으나, 저장/수정 시 컬럼이 정상적으로 작동하지 않는 문제가 발생함.

---

### **문제 코드**

#### **BaseEntity**
```java
@Getter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @CreatedBy
    @Column(length = 100, updatable = false)
    private String createdBy;

    @LastModifiedDate
    private LocalDateTime updatedAt;

    @LastModifiedBy
    @Column(length = 100)
    private String updatedBy;

    private LocalDateTime deletedAt;

    @Column(length = 100)
    private String deletedBy;

    @Column(nullable = false)
    private boolean isDeleted = false;

    public void setDelete(LocalDateTime deletedAt, String deletedBy) {
        this.deletedAt = deletedAt;
        this.deletedBy = deletedBy;
        this.isDeleted = true;
    }
}
```

---

### **원인 분석**
`@CreatedBy`와 `@LastModifiedBy`가 작동하기 위해서는 **`AuditorAware`** 구현체가 필수적으로 필요합니다. Spring Data JPA의 `@EnableJpaAuditing` 설정과 함께 `AuditorAware` 빈이 주입되지 않으면 `@CreatedBy` 및 `@LastModifiedBy`의 값은 자동으로 채워지지 않습니다. 
기존 모놀리식 구조에선 Spring Security를 통해 사용자 정보를 활용해 `AuditorAware`를 쉽게 구현할 수 있지만 MSA구조의 프로젝트를 진행하면서 Spring Security를 이용하지않아 직접 사용자 정보를 헤더값에서 받아와 구현해야합니다.

---

### **해결 방법**

#### 1. **Auditing 설정 추가**

`@EnableJpaAuditing`를 통해 JPA Auditing 기능을 활성화하고 `auditorAwareRef`를 설정합니다.

##### **AuditingConfig 클래스**
```java
@Configuration
@EnableJpaAuditing(auditorAwareRef = "auditorAwareImpl")
public class AuditingConfig {
    // AuditorAware Bean을 주입
}
```

---

#### 2. **AuditorAware 구현체 작성**

`AuditorAware`를 구현하여 현재 사용자 정보를 제공해야 합니다. 여기서는 HTTP 요청의 `X-Username` 헤더 값을 통해 사용자 정보를 가져오도록 설정합니다.

##### **AuditorAwareImpl 클래스**
```java
@Component
public class AuditorAwareImpl implements AuditorAware<String> {

    @Override
    public Optional<String> getCurrentAuditor() {
        ServletRequestAttributes attributes = (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
        if (attributes != null) {
            HttpServletRequest request = attributes.getRequest();
            String username = request.getHeader("X-Username");
            if (username != null) {
                return Optional.of(username);
            }
        }
        return Optional.of("anonymous"); // 기본값 설정
    }
}
```

---

#### 3. **결과**
- `AuditingConfig` 클래스에서 `auditorAwareRef`로 `AuditorAwareImpl`을 설정해줌.
- `AuditorAwareImpl` 클래스에서 HTTP 요청의 `X-Username` 값을 통해 현재 사용자를 가져오도록 함.
- 이제 `@CreatedBy`, `@LastModifiedBy` 애너테이션이 정상적으로 작동하여 데이터 저장 및 수정 시 자동으로 값이 채워짐.

---

### **결론**
**원인**  
- `@CreatedBy`와 `@LastModifiedBy`는 `AuditorAware` 구현체가 필요하지만 설정이 누락됨.

**해결 방법**  
1. `AuditingConfig`에 `@EnableJpaAuditing` 설정 추가  
2. `AuditorAwareImpl` 클래스에서 사용자 정보를 가져오는 로직 구현  

**결과**  
- `@CreatedBy`와 `@LastModifiedBy` 필드가 정상적으로 사용자 이름을 기록함.

---

### **추가 확인 사항**
- HTTP 요청에서 `X-Username` 헤더를 보내는지 확인 필요.
- 테스트 시 `AuditorAwareImpl`가 제대로 동작하는지 검증.  
  (e.g., Spring Boot Test에서 MockMvc를 사용해 헤더값 설정)
