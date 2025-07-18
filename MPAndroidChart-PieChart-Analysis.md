# MPAndroidChart의 PieChart 분석기

## 1. 개요
MpAndroidChart 라이브러리의 PieChart 기능을 분석한 글입니다.
[블로그에 작성한 글](https://sfida.tistory.com/166)을 요약하였습니다.

**MPAndroidChart를 이용하면서 불편한 점**
 - 색상 누락
 - 색상을 Integer 타입으로 저장
 - 속성과 메서드 접근 방식 불일치

<br>

## 2. 데이터 구조 분석
**PieEntry : 각 파이 조각의 값과 라벨을 구성**

**상속 구조**
```
PieEntry -> Entry -> BaseEntry
```

**특징**
 - 일관된 데이터 구조
 - 캡슐화와 책임 분리

<br>

## 3. 파이 차트 분석

**1) PieChart 클래스**

**상속 구조**
```
PieChart -> PieRadarChartBase -> Chart
```

**주요 메서드**
 - init(): 렌더러 초기화.
 - onDraw(): 실제 차트 그리기.
 - calculateOffsets(), calcAngles() 등으로 차트 영역과 각도 계산.

<br>

**2) Renderer 클래스**

**상속 구조**

```
Renderer -> DataRenderer -> PieChartRenderer
```

**역할 분담**
 - Renderer: 화면 영역 관리.
 - DataRenderer: 공통 페인트 및 애니메이션 처리.
 - PieChartRenderer: 파이차트 전용 그리기 로직 처리.


<br>

## 4. 마무리
[GitHub Repository](https://github.com/Meezzi/custom-pie-chart-android)
<br>
[더 자세한 분석](https://sfida.tistory.com/166)
