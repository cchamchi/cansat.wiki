본 예제는 IMU값을 읽고 2축 서보 모터를 제어 합니다. 

IMU의  roll 값으로 수직 서보 모터를 제어하고
z축 yaw 값으로 수평 서보 모터를 제어합니다. 

캔 위성을 기울이는 대로 2축 서보 모터가 움직입니다. 

수평축 pan 모터를 DTLM0, 수직축 tilt 모터를 DTLM1 에 연결합니다. 


아래 코드 중에 

      vAngle=map(gyro[0],-50,50,20,130);
      hAngle=map(gyro[2],-40,40,170,10);

이 부분이 IMU값을 서보모터의 각도로 변환하는 부분입니다.

mapping 방식을 변환하면 움직임 변화량을 조절할수 있습니다.

Serial monitor에 찍히는 yaw값을 보고 0 도를 향하게 돌려 줍니다.

https://github.com/cchamchi/cansat/blob/master/libraries/cansat/examples/IMU_Servo/IMU_Servo.ino

    #include <CansatDebug.h>
    #include <CansatIMU.h>
    #include <CansatSystem.h>
    #include <Servo.h>
    
    Servo vServo;
    Servo hServo;
    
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
      
      // you can change mapping value for the quick response
      // I mapped roll(-50~50) to vertial angle(20~130)
      vAngle=map(gyro[0],-50,50,20,130);
      // I mapped yaw(-40~40) to horizontal angle(170~10)
      // You have to face to zero yaw direction..may be a south
      // watch the serial monitors yaw value
      hAngle=map(gyro[2],-40,40,170,10);
    
      vServo.write(vAngle);
      hServo.write(hAngle);
      
    }