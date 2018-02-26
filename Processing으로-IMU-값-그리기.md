IMU값(roll/pitch/yaw)값을 그래픽으로 그려봅시다
우선 processing 이라는 툴을 다운 받습니다.  https://processing.org/download/
이 툴은 그래픽을 쉽게 그려주는 툴입니다. 

## cansat 프로그램 
파일/예제/cansat/IMUtest를 선택합니다. 
이 프로그램은 시리얼 모니터 출력과 processing 출력 두가지를 할수 있도록 되어 있습니다. 
기본적으로 시리얼 모니터에 출력하도록 되어 있습니다. 
코드에 보면 #define을 아래와 같이 수정해 주세요

#define OUTPUT_PROCESSING

//#define OUTPUT_SERIAL_MONITOR

그러면 processing이 읽을 수 있도록 데이터를 출력합니다. 

##  processing 프로그램
cansat이 보내준 IMU데이터 값을 받아서 그래픽으로 표현하는 프로그램입니다. 
아래 파일을 다운 받아서 

https://github.com/cchamchi/cansat/blob/master/libraries/cansat/examples/IMUtest/processing/CansatCompass/CansatCompass.pde
### processing compass프로그램 다운 받는 방법
1. copy&paste
  위의 링크를 클릭하고 해당 코드를 drag하여 copy한후 processing을 열고 새 파일에 붙여넣기 합니다.
2.https://github.com/cchamchi/cansat 을 클릭하여 녹색 버튼(clone or download)늘 누른후
  download zip을 선택하여 다운된 파일안에 해당 파일을 더블클릭 합니다. 

클릭하면 자동으로 processing이 실행 됩니다. (`processing 을 먼저 설치해야 합니다`)


