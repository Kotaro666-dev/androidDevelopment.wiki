# drawableにデザインを設置

```
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <solid android:color="#ffffffff" />
    <stroke
        android:width="3dp"
        android:color="@color/theme_color" />
    <corners android:radius="50dp" />
</shape>
```

# xml で background に当てはめる

```
android:background="@drawable/outlined_button"
```

# デザインしたボタンが MaterialButton のデザインにオーバーライドされてしまう問題

`<Button>`タグではなく、`<android.widget.Button>`タグを使用する

```
    <android.widget.Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:background="@drawable/outlined_button"
        android:text="サンプル系ボタン" />
```

参考資料：https://stackoverflow.com/questions/64722733/android-background-drawable-not-working-in-button-since-android-studio-4-1

# Include でレイアウトを再利用

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <android.widget.Button
        android:id="@+id/filled_button"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="@drawable/filled_button"
        android:text="test"
        android:textColor="@color/white"
        android:textFontWeight="700"
        android:textSize="20sp" />

</LinearLayout>
```

使う時

```
    <include
        android:id="@+id/outlined_button"
        layout="@layout/outlined_button"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="32dp"
        android:layout_marginTop="20dp"
        android:layout_marginEnd="32dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/text_view"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/text_view" />
```

## 問題

include タグでは、定義したアトリビュートをオーバーライドできない。

> 21

Include cannot be used to "overrride" children properties. It doesn't know which type of layout you will include, it will only inflate it and add it to the current layout.

参考資料：https://stackoverflow.com/questions/9127013/include-a-textview-and-override-the-text