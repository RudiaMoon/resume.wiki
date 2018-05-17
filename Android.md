- [안드로이드 앱 개발자가 제안하는 디자인 방법론 – 3. DPI, DIP(DP) 개념](goo.gl/YRXDBp)
- EditText 초기 자동 포커스 막기.(http://egloos.zum.com/uknowapps/v/1812401)
  - Android 상위에 포커스 막기. android:focusable="true"android:focusableInTouchMode="true"

- layout_gravity 와 gravity 속성차이
layout_gravity는 wrap_content로 되어있을 때 전체 화면에서 오른쪽/왼쪽/가운데를 설정 함.
gravity는 TextView에서 match_parent를 했다면 그 내부 속성값에 오른쪽/왼쪽/가운데를 설정 함. 

- Relative 배치관련 정리 글
http://lsit81.tistory.com/entry/Android-RelativeLayout-%EB%B0%B0%EC%B9%98-%EA%B4%80%EB%A0%A8

- LinearLayout weight 
http://recipes4dev.tistory.com/89

- 프린터 인쇄
 - 설명 URL : 
  1) http://limts28.tistory.com/469
  2) http://blog.tstore.co.kr/110
  3) http://fishpoint.tistory.com/1396
  4) https://github.com/ervitis/EasyPrinter/blob/master/src/com/easyprinter/MainActivity.java
 - 팀장님이 찾아준 소스 URL:

- 해결한 소스 URL : https://github.com/mobileprint/android-print-sdk 
  printSDKSample폴더 임포트 시키고 menifest에 MainActivity 지움 / compileSDK는 19버전으로 맞추기

