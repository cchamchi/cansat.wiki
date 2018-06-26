캔위성의 비행 경로 GPS 데이터를 구글 earth에서 분석해 보자

구글 earth에 위치정보를 입력할수 있는 KML(Keyhole Markup Language)파일은 여러가지 기능을 할수 있고 다양한 문법이 존재한다.

자세한 설명은 [여기](https://developers.google.com/kml/documentation/?hl=ko)를 참고하세요

그중에서  [시간 및 애니메이션 기능](https://developers.google.com/kml/documentation/time?hl=ko)을 이용해서 비행 경로를 분석해 본다.

# 경로를 따라 이동하는 위치 지점 표시



### 큰 뼈대 
아래와 같은 큰 뼈대 속에 내용을 넣으면 된다.

    <?xml version="1.0" encoding="UTF-8"?>
    <kml xmlns="http://www.opengis.net/kml/2.2">
      <Document>
      내용....
      내용....
      </Document>
    </kml>

### kml 이름 정하기
    <name>Points with TimeStamps</name>

### Icon style 정하기

     <Style id="hiker-icon">
      <IconStyle>
        <Icon>
          <href>http://maps.google.com/mapfiles/kml/pal4/icon49.png</href>
        </Icon>
        <hotSpot x="0" y=".5" xunits="fraction" yunits="fraction"/>
      </IconStyle>
    </Style>

### Icon을 지정한 위치에 표시하기

    <Placemark>
      <TimeStamp>
        <when>2007-01-14T21:05:43Z</when>
      </TimeStamp>
      <styleUrl>#hiker-icon</styleUrl>
      <Point>
        <coordinates>127.0653686,37.2894783,150.5</coordinates>
      </Point>
    </Placemark>

longitude(경도)latutude(위도),altitude(고도) 순서이다. North, East는 양수로, 반대는 음수로 적는다.

이 예제는 실제 캔위성이 낙하는 데이터로 만들어 보았다. 

[TimeStamp_cansat20180623](https://github.com/cchamchi/images/blob/master/TimeStamp_cansat20180623.kml)



