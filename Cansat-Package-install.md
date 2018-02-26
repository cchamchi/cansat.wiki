Arduino IDE는 Arduino 뿐 아니라 여러가지 HW/SW를 추가하여 프로그램 할수 있습니다.
기본적으로 설치된 HW/SW외에 새로운 패키지를 추가하는 방법은 다음과 같습니다. 

##  HW 패키지 추가하기
상단 "툴" 메뉴/보드/보드매니저 를 선택하시면
![](https://github.com/cchamchi/images/blob/master/boardm.PNG)

arduino IDE에 공식적으로 추가할수 있는 보드 리스트가 보입니다.

Cansat package의 경우 비공식 패키지이므로 보드매니저가 해당 패키지를 찾을수 있도록 해주어야 합니다. 

## 추가적인 보드매니저 URLs 지정하기
상단 "파일" 메뉴/환경설정 을 선택하시면
https://github.com/cchamchi/images/blob/master/urls.PNG

추가적인 보드 매니저 URLs 에 
https://github.com/cchamchi/arduinoPackages/releases/download/index/package_cansat_USB_Atmega128_index.json
을 추가한후 "확인" 눌러 주세요

##  cansat 패키지 추가하기
다시 상단 "툴" 메뉴/보드/보드매니저 를 선택하시고 검색 란에 cansat 이라고 치면 cansat package가 보이고
최신 버전으로 설치를 진행하시면 됩니다. 
![](https://github.com/cchamchi/images/blob/master/boardcan.PNG)

이제 툴/보드 를 선택하시면 설치된 cansat package가 보이게 됩니다 
Cansat(USB Atmega128 11M)을 선택하시면 됩니다. 

![](https://github.com/cchamchi/images/blob/master/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202018-02-26%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%2011.38.31.png)