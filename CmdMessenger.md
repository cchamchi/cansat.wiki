아두이노와 PC간에 command를 주고 받을수 있는 protocol

아두이노 홈페이지에서 찾을 수 있다. 현재 4.0까지 나와있음

https://github.com/thijse/Arduino-CmdMessenger

기본 적인 구조는 아래 그림과 같다. 시리얼 포트를 통해 CmdID,para1,para2...paraN 의 형태로 command를 주고 받는다

![](https://github.com/cchamchi/images/blob/master/cmdmessenger.png)

아두이노 코드는 

### Step1 시리얼 포트와 CmdMessenger object 연결

    // Attach a new CmdMessenger object to the default Serial port
    CmdMessenger cmdMessenger = CmdMessenger(Serial);

### Step2 command List 선언

    enum
    {
      kAcknowledge,
      kError,
      kSetLed, // Command to request led to be set in specific state
      kSetLedFrequency,
    };