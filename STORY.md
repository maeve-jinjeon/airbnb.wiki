<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">스토리</h2>

No | Story
-- | --
1 | GNB(로고, 메뉴, 마이페이지)가 상단, 검색바가 하단에 렌더링된다.
2 | 검색바에서 체크인 ∙ 체크아웃 영역 클릭 시 여행 기간 입력을 위한 캘린더가 모달창으로 뜬다.
3 | 캘린더 모달창에서 체크인 ∙ 체크아웃 날짜 설정을 한다.
4 | 검색바에서 요금 영역을 클릭 시 설정된 날짜에 따른 숙소들의 가격 범위를 표시하는 모달창이 뜬다.
5 | 가격 모달창에서 레인지 슬라이더와 입력값을 이용해 가격 범위를 조절한다.
6 | 검색바에서 인원 영역을 클릭하면 게스트 인원을 입력하는 모달창이 뜬다.
7 | 인원 모달창에서 성인와 어린이에 따라 인원 수를 입력한다.
8 | 검색바에서 입력한 결과를 통해 반응형으로 결과가 왼쪽에 숙소 리스트, 오른쪽에 지도, 상단 GNB에 미니 검색바가 렌더링된다.
9 | 숙소 리스트에서 위시 리스트 버튼을 제외한 영역을 클릭 시 해당 숙소 예약 모달창이 렌더링된다.
10 | 로그인 기능이 동작한다.

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✔ 스토리 1</h3>

No | Task | Condition
-- | -- | --
1 | GNB(로고, 메뉴, 마이페이지)가 상단, 검색바가 하단에 렌더링된다. |  
1-1 | 페이지 렌더링 시 로고, 메뉴(숙소 ∙ 체험 ∙ 온라인 체험), 마이페이지의 순서대로 버튼이 있는 GNB를 상단에 렌더링한다. | 버튼들은 hover 효과만 주고 동작하지 않음
1-2 | GNB 아래에 날짜(체크인 ∙ 체크아웃), 요금, 인원을 기반으로 숙소를 검색할 수 있는 검색바를 렌더링한다. |  
1-3 | (추가) 하단 컨텐츠들을 렌더링한다 |  

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✔ 스토리 2</h3>

No | Task | Condition
-- | -- | --
2 | 검색바에서 체크인 ∙ 체크아웃 영역 클릭 시 여행 기간 입력을 위한 캘린더가 모달창으로 뜬다. |  
2-1 | 캘린더의 첫 렌더링 시 현재 달과 다음 달 2개월 간의 일정이 렌더링된다. |  
2-2 | 좌측 화살표를 클릭 시 이전 두 달에 대한 캘린더가 슬라이딩된다. |  
2-3 | 우측 화살표를 클릭 시 이후 두 달에 대한 캘린더가 슬라이딩된다. |  
  |  

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✔ 스토리 3</h3>

No | Task | Condition
-- | -- | --
3 | 캘린더 모달창에서 체크인 ∙ 체크아웃 날짜 설정을 한다. |  
3-1 | 날짜를 처음 클릭 시 체크인 텍스트 필드에 해당 일자가 입력된다. |  
3-2 | 다음 날짜를 클릭 시 체크아웃 텍스트 필드에 해당 일자가 입력된다. |  
3-3 | 다음 날짜를 클릭 시 클릭된 날짜가 체크인 날짜보다 앞선 경우, 클릭된 날짜가 체크인 날짜, 기존의 체크인 날짜가 체크아웃 날짜로 변경되어 입력된다. |  
3-4 | 같은 날짜를 두 번 클릭할 시 해당 일자가 체크인, 체크아웃에 함께 입력된다. |  
3-5 | 체크인, 체크아웃 날짜가 입력될 시 X버튼이 노출된다. |  
3-6 | X버튼을 클릭 시 입력된 값을 초기화한다. |  
3-7 | 모달창 이외의 영역을 누를 시 모달창이 닫힌다.

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✔ 스토리 4</h3>

No | Task | Condition
-- | -- | --
4 | 검색바에서 요금 영역을 클릭 시 설정된 날짜에 따른 숙소들의 가격 범위를 표시하는 모달창이 뜬다. |  
4-1 | 설정된 날짜를 캘린더에서 설정한 상태로부터 가져온다. |  
4-2 | 설정된 날짜를 서버로 보내, 가격 데이터를 불러온다. |  
4-3 | 모달창 이외의 영역을 누르면 모달창이 닫힌다.

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✔ 스토리 5</h3>

No | Task | Condition
-- | -- | --
5 | 가격 모달창에서 레인지 슬라이더와 입력값을 이용해 가격 범위를 조절한다. |  
5-1 | 가격 데이터를 통해 슬라이더가 양 끝에 있는 레인지 슬라이더를 만든다. | 왼쪽 버튼은 최저값, 오른쪽 버튼은 최고값만을 의미한다.
5-2 | 가격 정보란에 최저 ∙ 최고값을 표시한다. |  
5-3 | 레인지 슬라이더를 이용해 가격을 설정할 수 있고, 슬라이더를 이동하면 가격범위 텍스트가 실시간으로 변경된다. | 슬라이더의 양 버튼은 서로 완전히 겹치거나 서로를 지나쳐 이동할 수 없다.
5-4 | 설정 범위 내의 그래프는 프라이머리 컬러로, 범위 밖의 그래프는 회색으로 처리한다. |  
5-5 | 슬라이더로 움직인 범위의 최저 ∙ 최고값이 검색바와 모달창에 입력된다. |  
5-6 | 값이 입력되는 즉시 검색바에는 X버튼이 활성화된다.

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✔ 스토리 6</h3>

No | Task | Condition
-- | -- | --
6 | 검색바에서 인원 영역을 클릭하면 게스트 인원을 입력하는 모달창이 뜬다. |  
6-1 | 인원 영역 클릭 시 게스트 인원 상태를 불러오고 인원 설정을 위한 모달창이 뜬다. |  
6-2 | 모달창 이외의 영역을 클릭 시 모달 창이 닫힌다.

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✔ 스토리 7</h3>

No | Task | Condition
-- | -- | --
7 | 인원 모달창에서 성인와 어린이에 따라 인원 수를 입력한다. |  
7-1 | 기본 및 최소값은 0, 최대값은 8로 설정하고, 더 감소하거나 증가할 수 없는 경우 각 버튼이 비활성화된다. |  
7-2 | 성인이 0으로 입력된 상태에서 어린이 ∙ 유아의 인원 수를 입력 시 자동으로 성인의 인원 수가 1로 변경된다. |  
7-3 | 인원 수 입력 시, 성인 ∙ 어린이가 입력될 경우 게스트, 유아가 입력될 경우 유아 상태가 증가한다. |  
7-4 | 상태에 따라 검색바에 게스트 ∙ 유아로 표기한다. |  
7-5 | 값이 입력되면 X버튼이 자동으로 활성화되며, X버튼을 누르면 값(상태)이 초기화 된다.

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✔ 스토리 8</h3>

No | Task | Condition
-- | -- | --
8 | 검색바에서 입력한 결과를 통해 반응형으로 결과가 왼쪽에 숙소 리스트, 오른쪽에 지도, 상단 GNB에 미니 검색바가 렌더링된다. |  
8-1 | 기존에 입력된 날짜, 금액, 인원 상태를 가져와 상단 GNB에 미니 검색바를 렌더링한다. |  
8-2 | 미니 검색바를 클릭할 시 메인 페이지와 동일한 큰 검색바가 노출된다. |  
8-3 | 검색바에 입력된 상태에 따라 서버로부터 필터링된 숙소 데이터를 가져온다. |  
8-4 | 숙소 데이터를 이용해 화면 좌측에 숙소 리스트를 렌더링한다. | 대표이미지, 위치, 이름, 옵션, 평점, 후기, 1박 요금, 총액(일정이 없을 시 보이지 않음)
8-5 | 화면 우측에 숙소의 위치와 1박 가격이 표시된 지도를 보여준다. |  
8-6 | 지도를 드래그 앤 드롭으로 움직이면 위치에 따른 필터 내용을 서버에 보내, 해당 데이터를 받아온다. |  
8-7 | 받아온 데이터를 통해 좌측 리스트와 우측 지도의 핀에 실시간으로 반영한다. |  
8-8 | 지도를 움직이며 검색하는 기능의 on/off 버튼, 지도 확대 축소 버튼은 실제로 작동한다.

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✔ 스토리 9</h3>

No | Task | Condition
-- | -- | --
9 | 숙소 리스트에서 위시 리스트 버튼을 제외한 영역을 클릭 시 해당 숙소 예약 모달창이 렌더링된다. |  
9-1 | 숙소 리스트에서 숙소를 클릭 시 조건에 따라 숙소 요금을 정산한 내용이 모달창으로 뜬다. |  
9-2 | 모달창 이외의 영역을 클릭 시 해당 모달창이 닫힌다. |  
9-3 | 체크인 ∙ 체크아웃 ∙ 인원 정보를 상태에서 불러와 모달창에 입력한다. |  
9-4 | 상태 중 설정되지 않은 값이 있을 경우, 각 폼을 눌러 정보를 입력한다. |  
9-5 | 예약하기 버튼을 누를 시 해당 일정과 인원으로 예약된다.

