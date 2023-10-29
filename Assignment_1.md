 쓰레기 소각장, 공동 묘지, 하수 처리장 등 위험 시설이나 혐오 시설 등이 자신의 지역에 들어오는 것을 반대하는 님비 (Nimby) 현상에 대해 배웠던 적이 있는데, 그러다보니 실제로 해당 시설의 분포 양상에 대해서 궁금해져서 장례시설 현황을 주제로 삼아 조사하였습니다.



1. 국가 공간 정보 포털  - 오픈 마켓에서 행정구역 시군구 경계를 들어가 부산 지역을 다운 받았습니다. 

https://user-images.githubusercontent.com/144187711/278895258-585206fe-b096-4a50-bb80-b6c75952d7fb.jpg

2. 좌표계를 설정하고 OpenStreet Map을 킵니다. 추가로, 국가정보공간포털에서 다운 받은 파일을 QGIS에서 불러옵니다.

https://user-images.githubusercontent.com/144187711/278895286-d48d4475-b8c0-42ef-9467-0d3bbcd184d0.jpg

3. 부산공공데이터포털에 들어가서 부산광역시 구군 장례시설 현황을 다운받습니다. (SHP 파일)

(https://user-images.githubusercontent.com/144187711/278896877-525835a1-114a-4035-92f2-120e41ee5c48.jpg)

4. QGIS에 4번 데이터를 추가합니다. 

https://user-images.githubusercontent.com/144187711/278896888-d0489d78-0d55-421f-a0fa-b5ecf38537b1.jpg

5. 미리 받아놓은 부산시 지도도 추가합니다.

https://user-images.githubusercontent.com/144187711/278896895-b00bf5fb-96fb-4887-b57d-e2e49140d732.jpg

6. 상단의 레이어에 들어가 지리 참조자를 들어갑니다. 그리고 그림 파일을 불러온 후 GCP를 10개 찍습니다.

https://user-images.githubusercontent.com/144187711/278896898-2969dc51-2c1d-4ff6-a69a-8519d1bf9bfb.jpg

7. GCP 10개를 바탕으로 지오레퍼런싱을 실행한 후 투명도를 낮추어 마무리합니다.

https://user-images.githubusercontent.com/144187711/278896901-5ae9821e-b218-4045-ae8c-1cdac1ce6ae3.jpg

애초에 경계 파일과 open street map 부터 미세한 차이가 있었기 때문에, 정확하게 수행하는 것은 무리일 것이라 짐작했습니다. 
정확한 위치를 찾아서 참고하는 것이 아닌 분포 양상을 보는 것이 소기의 목적이었던만큼 이 정도로 만족하며 이만 글을 마치겠습니다.