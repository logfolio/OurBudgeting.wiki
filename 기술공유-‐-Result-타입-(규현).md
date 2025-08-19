# Result - 코틀린 문법 중 하나

- Result는 성공값과 실패 중 하나를 나타내는 구분된 유니온 타입입니다.
- 구분된 유니온 타입이란 성공과 실패 중 하나의 값만 가질 수 있음을 의미합니다.

## 구성요소

### 타입

- **Companion** - `success(value: T)`와 `failure(exception: Throwable)`을 생성하는 정적 메서드를 포함합니다. 
- 때문에 우리가 result 라는 객체를 생성할 필요없이 `Result.success`, `Result.failure` 같은 함수를 사용할 수 있습니다.

```kotlin
public companion object {
   /**
    * Returns an instance that encapsulates the given [value] as successful value.
    */
   @Suppress("INAPPLICABLE_JVM_NAME")
   @InlineOnly
   @JvmName("success")
   public inline fun <T> success(value: T): Result<T> =
       Result(value)

   /**
    * Returns an instance that encapsulates the given [Throwable] [exception] as failure.
    */
   @Suppress("INAPPLICABLE_JVM_NAME")
   @InlineOnly
   @JvmName("failure")
   public inline fun <T> failure(exception: Throwable): Result<T> =
       Result(createFailure(exception))
}
```

### 프로퍼티

```kotlin
public value class Result<out T> @PublishedApi internal constructor(
   @PublishedApi
   internal val value: Any?
) : Serializable {
   /**
    * Returns `true` if this instance represents a successful outcome.
    * In this case [isFailure] returns `false`.
    */
   public val isSuccess: Boolean get() = value !is Failure

   /**
    * Returns `true` if this instance represents a failed outcome.
    * In this case [isSuccess] returns `false`.
    */
   public val isFailure: Boolean get() = value is Failure
```

- `isSuccess: Boolean` - 성공한 결과인지 확인, true 이면 성공
- `isFailure: Boolean` - 실패한 결과 인지 확인, true 이면 실패

## 함수

### `exceptionOrNull()` - 예외만 추출

```kotlin
val result = fetchUserData(-1)
val exception = result.exceptionOrNull()
if (exception != null) {
    println("오류 발생: ${exception.message}")
}
```

### `fold()` - 성공 실패 케이스를 한 번에 처리

```kotlin
val message1 = successResult.fold(
    onSuccess = { value -> "성공: $value" },
    onFailure = { exception -> "실패: ${exception.message}" }
)
```

### `getOrDefault()` - 실패시 기본값만 사용

```kotlin
val value1 = successResult.getOrDefault("기본값")
val value2 = failureResult.getOrDefault("기본값")

println("성공 케이스: $value1")  // Hello World
println("실패 케이스: $value2")  // 기본값
```

### `getOrElse()` - 실패시 동적으로 람다함수 실행

```kotlin
val value3 = successResult.getOrElse { exception -> 
    "오류로 인한 기본값: ${exception.message}" 
}
val value4 = failureResult.getOrElse { exception -> 
    "오류로 인한 기본값: ${exception.message}" 
}

println("성공 케이스: $value3")
println("실패 케이스: $value4")
```

### `getOrNull()` - 안전한 값 추출

```kotlin
val value5 = successResult.getOrNull()  // "Hello World"
val value6 = failureResult.getOrNull()   // null

println("성공 케이스: $value5")
println("실패 케이스: $value6")

// null 체크와 함께 사용
fetchUserData(1).getOrNull()?.let { userData ->
    println("사용자 데이터: $userData")
}
```

### `getOrThrow()` - 실패시 예외 발생, 성공시 값

```kotlin
try {
    val value7 = successResult.getOrThrow()
    println("성공 케이스: $value7")
    
    val value8 = failureResult.getOrThrow() // 여기서 예외 발생
    println("이 줄은 실행되지 않음")
} catch (e: Exception) {
    println("예외 발생: ${e.message}")
}
```

### `map()` - 성공 값 변환시 사용

```kotlin
val mappedSuccess = successResult.map { value -> 
    value.uppercase() 
}
val mappedFailure = failureResult.map { value -> 
    value.uppercase() 
}

println("성공 케이스 변환: ${mappedSuccess.getOrNull()}")  // HELLO WORLD
println("실패 케이스 변환: ${mappedFailure.getOrNull()}")  // null (변환 안됨)
```

### `mapCatching()` - 안전한 변환

```kotlin
val numbers = arrayOf(10, 20, 30)
val safeAccess1 = Result.success(1).mapCatching { index ->
    numbers[index] // 성공: 20
}
val safeAccess2 = Result.success(5).mapCatching { index ->
    numbers[index] // 실패: IndexOutOfBoundsException
}

println("배열 인덱스 1 접근: ${safeAccess1.getOrNull()}") // 20
println("배열 인덱스 5 접근: ${safeAccess2.getOrNull()}") // null
```

*등등 더 많이 있습니다.*

## Result vs Boolean

- Result 타입이 성공과 실패의 정보를 캡슐화 하고 있다는 것은 알겠는데, 그럼 **Boolean 타입을 사용하는 것과 무슨 차이가 있나?
- Boolean 타입은 성공,실패 상태만을 가질 수 있는 반면, Result 타입은 성공시 결과값을 포함하고, 실패시 예외처리에 대한 구체적 정보를 갖고 있습니다.

```kotlin
class NetworkException(message: String) : Exception(message)
class PermissionException(message: String) : Exception(message)

// Kotlin 표준 Result 사용하는 버전
fun saveUserData(): Result<String> {
    return try {
        // 실제 저장 로직
        // 네트워크 호출, 파일 저장 등...
        
        // 성공 시
        Result.success("데이터가 성공적으로 저장되었습니다")
        
    } catch (e: Exception) {
        when {
            // 네트워크 관련 오류
            e.message?.contains("network") == true -> 
                Result.failure(NetworkException("네트워크 연결을 확인해주세요"))
            
            // 권한 관련 오류  
            e.message?.contains("permission") == true -> 
                Result.failure(PermissionException("저장 권한이 필요합니다"))
            
            else -> Result.failure(e)
        }
    }
}
```

- 이처럼 Boolean을 사용하는 경우는 실패와 성공 유무만 알 수 있지만,
- Result 타입은 실패에 대한 정보를 갖고 대응할 수 있다는 것이 가장 큰 차이점이자 Result를 사용하는 이유입니다.