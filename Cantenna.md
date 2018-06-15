# Index
![](https://camo.githubusercontent.com/f27a7df324c0b8ef87c77894868bf5f62af8f506/68747470733a2f2f732e656372617465722e636f6d2f73746f7265732f3237333836312f353036663434316633323861345f3237333836316e2e6a7067)

캔위성과 지상국의 통신은 BT모듈과 어댑터를 이용한다. 현재 장착된 다이폴 안테나는 감도가 1dB로 100m정도의 거리에서 통신이 가능하다. 통신 거리를 증가 시키기 위해 can antenna 를 제작해 본다.

이론 지식

인터넷을 통해 검색해 보면 수많은 자료가 있다. [클릭](https://propakistani.pk/2010/03/19/how-cantenna-works-technically/)

![](https://camo.githubusercontent.com/44489333858d793f635170620aacea46a85a4a61/68747470733a2f2f70726f70616b697374616e692e706b2f77702d636f6e74656e742f75706c6f6164732f323031302f30332f303033332e6a7067)


기본적인 원리는 한쪽면이 개방된 원통의 공진을 이용하는 것이다. 아래 그림처럼 파장의 3/4길이의 원통을 사용하여 waveguide를 형성 시킨다.

![](https://camo.githubusercontent.com/6db4300e16ae31c996cae13687b8bfa17043bfd7/68747470733a2f2f70726f70616b697374616e692e706b2f77702d636f6e74656e742f75706c6f6164732f323031302f30332f303034322e6a7067)

증폭시키고 싶은 주파수에 따라 원통의 길이, 지름, active element 의 위치 및 길이가 정해 진다. 아래를 클릭하면 각각의 파라메터를 계산할수 있다. 중요한 것은 원통의 지름에 따라 증폭의 대역이

[파라메터 계산기](https://www.changpuak.ch/electronics/cantenna.php)

Dongwon Lee(https://github.com/cchamchi/cansat.wiki.git)