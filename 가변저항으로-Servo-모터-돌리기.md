캔위성의 확장 핀을 이용하여 가변저항으로 Servo 모터를 돌려 봅시다

## 서보 모터 동작 원리
서보 모터는 일반 모터와 달리 회전 반경이 정해져 있습니다. 
종류에 따라 다르지만 일반적으로 약 0~270도 범위의 회전각을 가집니다.

서보모터에는 3개의 단자가 있습니다. 
검은색(또는 갈색), 붉은색, 황색(또는 주황색, 흰색)이며 붉은색 선은 +전원, 검은색 선은 -전원에 연결되어 
서보모터에 전기를 공급하는 역할을 하며, 노란색 선은 서보모터의 동작을 제어하는 신호선입니다
서보모터의 회전 각도는 아래 그림과 같이 PWM (펄스폭변조) 방식으로 제어합니다.
![](https://www.kocoafab.cc/data/150121032356.png)
 

## HW연결
우선 아래와 같이 연결해 주세요

![](https://github.com/cchamchi/images/blob/master/a0_sevo1.png)

![](https://github.com/cchamchi/images/blob/master/a0_servo2.png)

서보 모터는 캔위성의 DTLM0에 가변저항은 ATLM0에 연결합니다. 

## SW 설명
파일/예제/cansat/A0_Servo를 선택합니다.

    #include <Servo.h>
    
    int varResisterPins=0;
    Servo myServo;
    
    void setup() {
      //attach servo ro DTLM0:
      myServo.attach(D0);
      //variable Resister set up as input
      pinMode(varResisterPins,INPUT);
      //Serial monitor;
      Serial.begin(9600);
    }
    
    void loop() {
      int value;
      int angle;
      // Read varResister
      value=analogRead(varResisterPins);
      
      //print Resister value to Serial monitor
      Serial.print("Resister value is\t");
      Serial.println(value);
    
      //mapping Resister value(0~1023) to servo angle(0~180)
      angle=map(value,0,1023,0,180);
      
      // rotate the servo
      myServo.write(angle);
      
      //wait until to rotate the servo motor
      delay(50);
      
    
    }