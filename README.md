
# Ex.No: 7 Design an application that draws basic graphical primitives on the screen.

## DATE : 2.12.2026

## AIM:

To create and design an android application that draws basic graphical primitives on the screen using Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Latest Version)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as “graphical″ and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Draw basic object details give in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:


Program to create and design an android application that draws basic graphical primitives on the screen.

```
DEVELOPED BY : M Mohamed Ashfaq
REGISTER NO  : 212224240090

```

## MAINACTIVITY.JAVA :

```

package com.example.mytechanim;

import android.os.Bundle;
import android.graphics.Bitmap;
import android.graphics.Canvas;
import android.graphics.Paint;
import android.graphics.Color;
import android.graphics.LinearGradient;
import android.graphics.Shader;
import android.widget.ImageView;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    ImageView graphicsView;
    Bitmap bitmap;
    Canvas canvas;
    Paint paint;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        graphicsView = findViewById(R.id.graphicsView);

        bitmap = Bitmap.createBitmap(
                800, 1200, Bitmap.Config.ARGB_8888);

        canvas = new Canvas(bitmap);
        paint = new Paint(Paint.ANTI_ALIAS_FLAG);

        // Premium background
        canvas.drawColor(Color.rgb(245, 241, 232));

        // Shape titles
        paint.setTextSize(55);
        paint.setColor(Color.rgb(20, 33, 61));
        paint.setStyle(Paint.Style.FILL);
        paint.setFakeBoldText(true);

        canvas.drawText("Circle", 160, 100, paint);
        canvas.drawText("Rectangle", 450, 100, paint);
        canvas.drawText("Square", 160, 650, paint);
        canvas.drawText("Line", 540, 650, paint);

        // Teal gradient circle
        paint.setShader(new LinearGradient(
                100, 150, 400, 520,
                Color.rgb(22, 140, 140),
                Color.rgb(15, 65, 100),
                Shader.TileMode.CLAMP));

        canvas.drawOval(80, 150, 400, 520, paint);

        paint.setShader(null);

        // Midnight navy rectangle
        paint.setColor(Color.rgb(20, 33, 61));
        paint.setStyle(Paint.Style.FILL);

        canvas.drawRect(450, 150, 700, 600, paint);

        // Soft lavender square
        paint.setColor(Color.rgb(155, 138, 196));
        paint.setStyle(Paint.Style.FILL);

        canvas.drawRect(80, 700, 400, 1050, paint);

        // Champagne gold line
        paint.setColor(Color.rgb(212, 175, 114));
        paint.setStrokeWidth(12);
        paint.setStyle(Paint.Style.STROKE);

        canvas.drawLine(550, 700, 550, 1050, paint);

        graphicsView.setImageBitmap(bitmap);
    }
}

```

## ACTIVITY_MAIN.XML :

```

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#D3D3D3">

    <!-- Space for Camera -->
    <View
        android:layout_width="match_parent"
        android:layout_height="55dp"/>

    <!-- Experiment Topic -->
    <TextView
        android:id="@+id/topicText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Basic Graphical Primitives"
        android:textSize="20sp"
        android:textStyle="bold"
        android:textColor="#000000"
        android:gravity="center"
        android:padding="12dp"
        android:background="#D3D3D3"/>

    <!-- Graphics Output -->
    <ImageView
        android:id="@+id/graphicsView"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:scaleType="fitCenter"
        android:contentDescription="Graphics Output"/>

</LinearLayout>


```


## OUTPUT : 

## MAINACTIVITY.JAVA :
<img width="2560" height="1440" alt="m" src="https://github.com/user-attachments/assets/c42a11a0-3571-4ef8-8bcd-05f0480bbc2e" />


## ACTIVITY_MAIN.XML :
<img width="2560" height="1440" alt="a" src="https://github.com/user-attachments/assets/d32f6a09-360e-426e-8c7c-00a827484fb4" />



## RESULT
Thus a Simple Android Application to create and design an android application that draws basic graphical primitives on the screen using Android Studio is developed and executed successfully.
