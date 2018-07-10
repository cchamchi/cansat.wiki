캔위성에서 기록한 GPS 데이터를 구글어스의 KML파일로 변환하는 python 을 알아보자

예제 코드는 [여기](https://developers.google.com/kml/articles/csvtokml#parsing-the-csv-file)에서 발췌하였다.

캔위성에서 기록한 csv로그 파일은 아래와 같다.

    date,time,time_index,mode,longitude,latitude,altitude,numsat,speed,cource,bearing,distance,controlangle
    90718,105851,563,1,127.10637,37.301155,81.8,12,0,166.32,251.2,3881.29,84.88
    90718,105852,564,1,127.10637,37.301155,81.9,12,0,166.32,251.2,3881.29,84.88
    90718,105853,565,1,127.10637,37.301155,81.9,12,0,166.32,251.2,3881.29,84.88
    90718,105854,566,1,127.10637,37.301155,81.9,12,0,166.32,251.2,3881.29,84.88
    90718,105855,567,1,127.10638,37.301155,82,12,0.01,166.32,251.2,3882.63,84.88
    90718,105856,568,1,127.10638,37.301155,82.2,12,0.01,166.32,251.2,3882.63,84.88
    90718,105857,569,1,127.10638,37.301151,82.3,12,0.02,166.32,251.21,3882.5,84.89
    90718,105858,570,1,127.10638,37.301151,82.4,12,0.01,166.32,251.21,3882.5,84.89

## 1. KML root만들기 

구글 어스의 KML 형태는 [여기](https://github.com/cchamchi/cansat/wiki/google-earth-%EC%97%90%EC%84%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B6%84%EC%84%9D)를 참고 하기 바란다
     
    <?xml version="1.0" encoding="UTF-8"?>
    <kml xmlns="http://www.opengis.net/kml/2.2">
       <Document>
        내용....
        내용....
       </Document>
    </kml>

파이선 라이브러중에 xml.dom.minidom 을 import 한다. DOM 형식에 대한 자세한 설명은 [여기](https://docs.microsoft.com/ko-kr/dotnet/standard/data/xml/xml-document-object-model-dom)참고하기 바란다.

    import xml.dom.minidom

우선 xml 전체 다큐먼트를 하나 만들고 그안에 하나씩 객체를 추가하는 방식을 사용한다.

    kmlDoc = xml.dom.minidom.Document()

이제 kmlDoc 이라는 큰 밑그림이 생겼다. 

    kmlElement = kmlDoc.createElementNS('http://www.opengis.net/kml/2.2', 'kml')
    kmlElement.setAttribute('xmlns','http://www.opengis.net/kml/2.2')
    kmlElement = kmlDoc.appendChild(kmlElement)

맨처음 있는 kml 요소를 만들고 kmlDoc에 append  시킨다. 다음은 Document 요소 이다.

    documentElement = kmlDoc.createElement('Document')
    documentElement = kmlElement.appendChild(documentElement)
같은 방법으로 documentElement을 생성하고 이번에는 kmlElement에 append시킨다. 

자 여기 까지 이해가 가는가? 

이제는 csv를 읽고 row 마다 placemark를 append해주면 된다. 