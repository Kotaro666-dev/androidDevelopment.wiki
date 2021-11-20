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