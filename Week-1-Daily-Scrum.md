# 📅 Week 1 - Daily Scrum

## 🔖 기간
2025.07.21 ~ 2025.7.25

<br>

## ✅ 이번 주 목표
- 통계 화면 구현, Firebase 연동
- 자산 관리 화면 구현
- 캘린더 화면 구현

<br>

## 🗂 스크럼 기록

### 📌 7/21 스크럼  
| 이름 | 오늘 할 일 | 추가 공부 | 회고 |
| --- | --- | --- | --- |
| 강민지 | 통계 화면 UI 구현 | [아키텍처 구성요소 UI 레이어까지](https://developer.android.com/courses/pathways/android-basics-compose-unit-4-pathway-1?_gl=1*1p1l713*_up*MQ..*_ga*MTIzNTIyMTY2OS4xNzUzMDU5OTE1*_ga_6HH9YJMN9M*czE3NTMwNTk5MTQkbzEkZzAkdDE3NTMwNTk5MTQkajYwJGwwJGgxNDYwNDM5NzU4) | K: Custom PieChart를 구현한 것<br>P: ViewModel의 상태 관리 학습 필요<br>T: ViewModel 코드랩 학습 |
| 이규현 | Wiki 기술공유 정리, 자산관리 화면 구현시작 | [jetpack compose 기초 codelab]( https://developer.android.com/codelabs/jetpack-compose-basics)| K: Custom Line chart 구현 <br>P: compose 기초 부족 <br>T: 코드랩 학습 | 
| 조민환 |  |  |  |

<br>

### 📌 7/22 스크럼  
| 이름 | 오늘 할 일 | 추가 공부 | 회고 |
| --- | --- | --- | --- |
| 강민지 | Firebase 연동 | [Compose의 ViewModel 상태](https://developer.android.com/codelabs/basic-android-kotlin-compose-viewmodel-and-state?hl=ko&continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fandroid-basics-compose-unit-4-pathway-1%3F_gl%3D1*1p1l713*_up*MQ..*_ga*MTIzNTIyMTY2OS4xNzUzMDU5OTE1*_ga_6HH9YJMN9M*czE3NTMwNTk5MTQkbzEkZzAkdDE3NTMwNTk5MTQkajYwJGwwJGgxNDYwNDM5NzU4%26hl%3Dko%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fbasic-android-kotlin-compose-viewmodel-and-state#0) | K: Firebase 연동후 정상적으로 데이터를 불러와진 것<br>P: android.gms 패키지를 찾을 수 없다는 오류 발생, 여러 방법을 시도해봤지만 오류가 사라지지 않음<br>T: 이슈 공유 |
| 이규현 | Custom TwoLineChart 구현 및 compose 기초 |[jetpack compose 기초 codelab]( https://developer.android.com/codelabs/jetpack-compose-basics)|  K: Custom TwoLineChart 구현 <br>P: compose 기초 부족 <br>T: 코드랩 학습  |  
| 조민환 | 캘린더 구현 | Hilt vs Koin 비교 | K: CalendarHeader 구현 <br>P: LocalDate, Clock 대체 <br>T: LocalDate, Clock 대체 찾아보기 |

<br>

### 📌 7/23 스크럼  
| 이름 | 오늘 할 일 | 추가 공부 | 회고 |
| --- | --- | --- | --- |
| 강민지 | 통계 화면 UI 구현 | Hilt vs Koin 비교 | K: 좀 더 분발하자.<br>P: 버전을 올려도 오류가 사라지지 않음, kotlin이나 apg 버전을 올릴 땐 상의를 하고 올리자.<br>T: 팀 협업이기에 다른 사람의 작업에 영향을 미칠 수 있는 것은 상의하기 |
| 이규현 | 자산관리 화면 UI 구현 | Hilt vs Koin 비교,[jetpackcompose layout 학습](https://developer.android.com/codelabs/jetpack-compose-layouts?) | K: 화면 UI 구현 시작 <br>P: FAB menu 구현 뒤로 미룸 <br>T: 공식문서외에도 코드 살펴볼 것 |
| 조민환 | 커스텀 캘린더 | LocalDate |  K: 라이브러리 삭제로 인한 코드 전면 수정 구현 <br>P: midSdk 버전 26으로 올림<br>T: minSdk 올리는 이유, 다른 방법 |

<br>

### 📌 7/24 스크럼  
| 이름 | 오늘 할 일 | 추가 공부 | 회고 |
| --- | --- | --- | --- |
| 강민지 | 통계 화면 UI 구현 완료 | Compose, xml 차이 | K: 파이차트 완료<br>P: 그 외 각 항목당 금액이 얼마인지 못한 것<br>T: 시간을 밀도있게 쓸 것 |
| 이규현 | TwolineChart 구현 | compose, xml 차이  |  K: TwolineChart 구현 <br>P: 역할이 늘어남 <br>T: 자산관리 화면 마무리 |
| 조민환 | 캘린더 날짜표시, 이벤트 표시 |  |  |

<br>

### 📌 7/25 스크럼  
| 이름 | 오늘 할 일 | 추가 공부 | 회고 |
| --- | --- | --- | --- |
| 강민지 | 데모, 홈 화면 추가 회의 및 일정 조정 | 공부한 것 문서화 |  |
| 이규현 |자산관리 화면 데모 시연 준비 및 홈 화면추가, 일정 조정  |  | K: 목표로한 자산관리 화면 구현 완료<br>P: 데이터를 고려해 동적으로 구현 필요<br>T: 데이터를 저장하는 것을 구현할때 다시 수정 할 것  |
| 조민환 | 캘린더 날짜표시, 이벤트 표시 |  |  |