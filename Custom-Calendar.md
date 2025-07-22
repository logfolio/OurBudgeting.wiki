### 왜 Android 기본 CalendarView를 사용하지 않는가? 
- 날짜 셀을 자유롭게 커스텀하기가 어렵습니다.
- Deprecated가 된 코드들이 많아 유지보수나 확장에 어려움이 있습니다.

### 왜 커스텀하는가?  
프로젝트에서 단순한 날짜 선택이 아닌 날짜와 관련된 정보를 UI로 보여주는것이 핵심입니다.

- 날짜별 셀을 커스텀하여 표시할 필요가 있습니다.
  - 구현하고자하는 날짜 밑에 있는 메모(금액 표시) 등 정보를 알려줄 수 있는 UI가 없습니다.
- 사용자가 특정 날짜를 선택하면, 그 날짜와 연관된 데이터를 하단에 리스트로 보여줘야 합니다.
- 기존 라이브러리는 날짜 표시와 선택에 대한 기능이 집중되어 있습니다.
- 추후 기능 확장에 대한 부분을 고려하였을 때 커스텀이 필요하다고 판단하였습니다.

**kalendar 라이브러리 분석**
- 둘 중 kalendar 라이브러리를 분석한 이유은 프로젝트에 적용할 내용이나 UI가 비슷하기 때문입니다. 
- 코드 분석(캘런더)
  - Header: 월/년 텍스트 표시, 왼쪽/오른쪽 화살표 표시
  - Scaffold: 날짜/요일 표 형식으로 표시, 날짜 클릭 처리를 위한 콜백 전달
  - Day: 개별 날짜 셀 표시

**개인 저장소**  
[ChoCalendar](https://github.com/mandol96/ChoCalendar)

참고한 라이브러리 
- [kizitonwose/Calendar](https://github.com/kizitonwose/Calendar)
- [hi-manshu/kalendar](https://github.com/hi-manshu/kalendar)