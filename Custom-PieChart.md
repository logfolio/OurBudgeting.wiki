# 나만의 PieChart 만들기

## 1. 개요
[MPAndroidChart의 PieChart를 분석한 내용](https://sfida.tistory.com/166)을 바탕으로 Compose로 PieChart를 새롭게 구현했습니다.
<br>
자세한 글은 [여기](https://sfida.tistory.com/167)에서 볼 수 있습니다.

<br>

## 2. 데이터 정의
- MPAndroidChart의 PieEntry와 유사하게 데이터를 정의
- 달라진 점은 색상을 관리하기 편하도록 color 필드를 Color 타입으로 포함

```
data class PieEntry(
    val value: Float,
    val label: String,
    val color: Color,
)
```

<br>

## 3. 차트 만들기
**1) 간단 파이 조각 만들기**

<img width="257" height="282" alt="image" src="https://github.com/user-attachments/assets/4ad38dd2-ccd9-4a1a-932f-8b8b0f35d774" />

**2) 간단 원형 차트 만들기**

<img width="261" height="271" alt="image" src="https://github.com/user-attachments/assets/09baad41-9490-4a9f-a731-30397743c2e8" />

**3) 파이 차트 만들기**

<img width="240" height="267" alt="image" src="https://github.com/user-attachments/assets/0e2d30b9-ca63-449e-a6c4-f8058f847114" />

**4) 선과 라벨 추가**

<img width="433" height="466" alt="image" src="https://github.com/user-attachments/assets/5b1d20b0-7a00-45ca-bbe2-ef20b17cdd24" />


<br>

## 4. 마무리
[더 자세한 글](https://sfida.tistory.com/167)
<br>
[PieChart를 직접 구현한 GitHub Repository](https://github.com/Meezzi/custom-pie-chart-android)

