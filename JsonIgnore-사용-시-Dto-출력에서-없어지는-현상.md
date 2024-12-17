## 🛠️ **트러블슈팅 위키**

### **`@JsonIgnore` 사용 시 Lazy 로딩과 관련된 에러 발생**

---

### **문제 상황**
- `@JsonIgnore`를 사용한 엔티티를 DTO로 변환하지 않고 그대로 출력할 때, **Lazy 로딩**된 컬럼의 정보를 접근하려고 하면 예외가 발생하는 문제가 발생함.
- 기존 코드에서 **Lazy 로딩된 관계 필드**에 접근하는 과정에서 `LazyInitializationException`이 발생했을 가능성이 있음.

---

### **문제 원인**

**1. Hibernate의 Lazy Loading**  
- 엔티티 관계 필드가 `FetchType.LAZY`로 설정된 경우, 관계 필드의 데이터는 **직접 접근**하기 전까지 로드되지 않습니다.  
- 예를 들어, `hubConnectionInfo.getFromHub()`와 같은 호출이 Lazy 필드에 접근하면, 이 필드가 아직 초기화되지 않은 상태일 경우 **Hibernate `LazyInitializationException`**이 발생합니다.

**2. JSON 직렬화 시 `@JsonIgnore`의 동작**  
- `@JsonIgnore`가 설정된 필드는 JSON 직렬화에서 무시되지만, 내부적으로 필드를 참조하거나 변환하려고 할 경우 여전히 Lazy 로딩이 발생합니다.  
- `Page<HubConnectionInfo>`를 그대로 반환하는 과정에서 `HubConnectionInfo` 엔티티 내의 `fromHub`와 `toHub`와 같은 Lazy 로딩 필드에 접근하면서 오류가 발생한 것입니다.

---

### **문제 코드**

#### **기존 코드**
```java
public class HubConnectionInfoPage extends PagedModel<HubConnectionInfoPage> {

    public HubConnectionInfoPage(Page<HubConnectionInfo> hubPage) {
        super(
                new PageImpl<>(
                        hubPage.getContent(), 
                        hubPage.getPageable(),
                        hubPage.getTotalElements()
                )
        );
    }
}
```

**문제점:**  
- `Page<HubConnectionInfo>`에서 엔티티를 그대로 출력할 때 **Lazy 로딩된 필드**에 접근하면서 `LazyInitializationException`이 발생합니다.

---

### **해결 방법**

**1. DTO 변환을 통해 Lazy 로딩 필드 접근 제어**  
- Lazy 로딩 필드에 접근하는 과정에서 발생하는 문제를 방지하기 위해 엔티티를 직접 반환하지 않고, **DTO로 변환**하는 방식을 사용합니다.  
- DTO 변환 시, 필요한 필드만 명시적으로 접근하여 Lazy 로딩을 강제로 수행하고, 문제가 발생하지 않도록 합니다.

---

#### **해결 코드**

```java
@Getter
@ToString
public class HubConnectionInfoPage extends PagedModel<HubConnectionInfoPage.HubConnectionInfoDto> {

    public HubConnectionInfoPage(Page<HubConnectionInfo> hubPage) {
        super(
                new PageImpl<>(
                        hubPage.getContent().stream()
                                .map(HubConnectionInfoDto::fromEntity) // DTO 변환
                                .collect(Collectors.toList()),
                        hubPage.getPageable(),
                        hubPage.getTotalElements()
                )
        );
    }

    @Getter
    @ToString
    public static class HubConnectionInfoDto {
        private final String hubConnectionInfoId;
        private final String fromHubId;
        private final String toHubId;

        private HubConnectionInfoDto(String hubConnectionId, String fromHubId, String toHubId) {
            this.hubConnectionInfoId = hubConnectionId;
            this.fromHubId = fromHubId;
            this.toHubId = toHubId;
        }

        public static HubConnectionInfoDto fromEntity(HubConnectionInfo hubConnectionInfo) {
            return new HubConnectionInfoDto(
                    hubConnectionInfo.getHubConnectionInfoId().toString(),
                    hubConnectionInfo.getFromHub().getHubId().toString(), // Lazy 필드 접근
                    hubConnectionInfo.getToHub().getHubId().toString()
            );
        }
    }
}
```

---

### **해결 방법 정리**

1. **DTO 변환 사용**  
   - 엔티티를 직접 반환하는 대신 DTO로 변환하는 과정을 통해 필요한 필드만 로드합니다.
   - `fromEntity` 메서드에서 명시적으로 Lazy 필드에 접근합니다.

2. **Lazy 로딩 문제 해결**  
   - DTO 변환 시 Lazy 로딩 필드에 접근이 발생하지만, 이 시점에서는 이미 **트랜잭션 내에서 처리되기 때문에 오류가 발생하지 않습니다.**

---

### **결과**

- **LazyInitializationException 해결:** Lazy 로딩 필드에 안전하게 접근 가능.
- **데이터 직렬화 개선:** 엔티티 대신 DTO를 반환함으로써 필요한 데이터만 직렬화.
- **유연성 확보:** DTO를 사용하여 클라이언트에 맞는 구조로 데이터 출력 가능.

---

### **결론**

**원인:**  
- Lazy 로딩된 필드를 엔티티 그대로 반환하는 과정에서 `LazyInitializationException`이 발생함.

**해결 방법:**  
- 엔티티를 DTO로 변환하여 필요한 필드만 명시적으로 접근하도록 변경.

**결과:**  
- Lazy 로딩 문제를 해결하고, DTO를 통해 직렬화 시 필요한 필드만 출력하게 됨.