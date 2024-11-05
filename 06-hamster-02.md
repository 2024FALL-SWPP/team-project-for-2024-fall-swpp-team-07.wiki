SketchFab에 있는 투명한 공 에셋들과 햄스터 무료 에셋을 unity로 import하여 햄스터 공을 제작하고자 하였다.
하지만 공이 굴러가며 햄스터가 발을 구르는 애니메이션을 구현하기 어려웠고 collider와 rigid body를 적용하니
공 안에 위치시킨 햄스터가 공 밖으로 튀어나오는 현상이 발생하였다.  

![](https://files.slack.com/files-pri/T07HFHKJC66-F07V0FWS9C1/_______________________________2024-11-03______________5.33.29.png)

https://sketchfab.com/3d-models/hamtaro-7d195612e7814905aa1bfefd13b80be1
https://sketchfab.com/3d-models/gachapon-ball-471a501039ae4758969137955c7e2ebd
https://sketchfab.com/3d-models/crystal-ball-2fe742813ce5431892112b8a0e399738


이후 SketchFab에서 다운로드 할 수 없었던 Hamster Ball 에셋을 개발자와의 컨택을 통해 무료로 받아 사용할 수 있게 되었다. 
![](https://files.slack.com/files-pri/T07HFHKJC66-F07VDKLV8TA/_______________________________2024-11-04______________8.18.54.png)


해당 파일을 Unity로 import하여 Texture을 입힌 모습은 아래와 같다.

<img width="438" alt="스크린샷 2024-11-05 오전 5 02 58" src="https://github.com/user-attachments/assets/1fd46fbc-4d72-479f-8f17-188127d03c82">


Animation을 구현한 모습이다.

https://github.com/user-attachments/assets/f9ce31eb-68be-40e7-b9ae-7f480a171a9b

walk -> run -> idle
