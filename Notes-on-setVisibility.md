##  Notes on android.view setVisibility

👉 **Visible** = The View is visible to the user 

◉ XML attribute: android:visibility="visible"

◉ Java code: view.setVisibility(View.VISIBLE);

◉ Integer Type: 0x0

◉ Constant Value: 0

👉 **Invisible** = The View is hidden to the user, but still takes up space in the layout

◉ XML attribute: android:visibility="invisible"

◉ Java code: view.setVisibility(View.INVISIBLE);

◉ Integer Type: 0x4

◉ Constant Value: 1

👉 **Gone** =  The View is completely hidden, and it does not take up space in the layout 

◉ XML attribute: android:visibility="gone"

◉ Java code: view.setVisibility(View.GONE);

◉ Integer Type: 0x8

◉ Constant Value: 2