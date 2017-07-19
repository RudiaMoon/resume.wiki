# Dialog 를 만들어서 show() 하는데 에러가 남.
07-12 11:17:44.854 16235-16235/com.merck.mbooksreader E/AndroidRuntime: FATAL EXCEPTION: main Process: com.merck.mbooksreader, PID: 16235                                                                    android.view.WindowManager$BadTokenException: Unable to add window -- token null is not for an application                                                                        at android.view.ViewRootImpl.setView(ViewRootImpl.java:571)                                                                            at android.view.WindowManagerGlobal.addView(WindowManagerGlobal.java:310)                                                                         at android.view.WindowManagerImpl.addView(WindowManagerImpl.java:85)                                                                            at android.app.Dialog.show(Dialog.java:319)
at com.merck.mbooksreader.activity.NoticeActivity$1.onClick(NoticeActivity.java:52)                                                                            at com.merck.mbooksreader.adapter.NoticeAdapter$1.onClick(NoticeAdapter.java:70)

참고 : http://www.androidpub.com/584702
해결방법 : getApplicationContext가 아닌 해당 액티비티.class로 사용해서 실행시킴.

# xml Class Cast 오류
1) java.lang.ClassCastException: android.widget.ToggleButton cannot be cast to android.app.Activity
2)  java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.FrameLayout.setOnClickListener(android.view.View$OnClickListener)' on a null object reference

해결방법 : 액티비티에 선언한 xml 타입이 달라서 나오는 이슈. xml변경하든 액티비티 소스 변경하기!
