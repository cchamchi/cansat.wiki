IMU 데이터로 부터 기울어진 정도를 알면
그 반대로 모터를 움직여서 항상 수평을 유지할 수 있습니다.

이 예제에서는 z축 yaw값과 roll값을 사용해 보겠습니다.

아래 그림과 같이 서보 모터를 연결합니다.

![](https://github.com/cchamchi/images/blob/master/stabilizer.png)

yaw값은 0도를 기준으로 CW(시계방향)이면 양수, CCW(반시계) 이면 음수를 나타냅니다.

서보 모터는 90도를 기준으로 CW이면 감소, CCW이면 증가 하게 됩니다. 

가령 yaw값 0, 서보 90도를 기준으로 할때, 캔위성이 10도만큼 CW 방향으로 돌면

yaw 값은 10이 됩니다. 이때 서보 모터가 방향을 유지하려면 90도에서 CCW방향으로(캔위성이 회전한 반대 방향)

으로 10만큼 회전해서 100도가 되어야 합니다. 

     hAngle=gyro[2]+90;  // 90 is horizontal offset for servo 

위와 같이 수평 서보 모터의 각도가 계산 됩니다. 

수평 서보 모터도 같은 원리가 되겠죠?

https://github.com/cchamchi/cansat/blob/master/libraries/cansat/examples/IMU_Servo1/IMU_Servo1.ino

    #include <CansatDebug.h>
    #include <CansatIMU.h>
    #include <CansatSystem.h>
    #include <Servo.h>
    
    Servo hServo;
    Servo vServo;
    
    
    void setup() {
      // cansat initialization
      CansatSystemInit();  
      // cansat IMU init. baud rate must be 115200
      cansatIMU.begin(115200);
      // attach servos
      //DTLM0-horizontal servo/DTLM1-vertical servo 
      hServo.attach(D0);
      vServo.attach(D1);  
      Serial.begin(115200);
    }
    
    void loop() {
      float gyro[3]; //[roll,pirch,yaw]  
      int vAngle,hAngle;
      
      //read IMU values [roll,pirch,yaw]  
      cansatIMU.read(gyro);
      Serial.print("gyro roll/yaw\t");      
      Serial.print(gyro[0]);
      Serial.print('\t');
      Serial.println(gyro[2]);
    
      // roll value control vertical servo
      // servo range is 0~180 degree, so keep 90 degree as refernce position
      // if roll is zero, it means x axis' rotation angle of cansat is zero 
      // then vAngle is 90 degree which means vertical servo stand up and face to front
      // if roll is negative value, it means cansat rotate to face down
      // then vAgnle will be below 90 degree and rotate backward
      // which means vertical servo keep to face to front regardless of cansat roll rotation
      vAngle=gyro[0]+90;  // 90 is vertical offset for servo 
      // yaw value control horizontal servo
      hAngle=gyro[2]+90;  // 90 is horizontal offset for servo 
    
      vServo.write(vAngle);
      hServo.write(hAngle);
      
    
    } 