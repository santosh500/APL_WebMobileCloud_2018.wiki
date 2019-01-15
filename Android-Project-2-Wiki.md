<h1>Android Project 2 Wiki</h1>
<hr>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Objective</h3>
<p>Learn Android Basics as well as Google Mobile Vision and Google Faces API. Utilize Android with device sensors.</p>
<br>
<h3>Features</h3>
<ul>
<li>Step Counter</li>
<li>Photo Viewer and Results Analysis</li>
<li>Video face tracker</li>
</ul>
<br>
<h3>Configuration</h3>
<ul>
<li>Download Mobile Vision by com.google.android.gms.samples.vision.face.multitracker</li>
<li>Configure FaceTrackerFactory </li>
<li>Android Nougat</li>
<li>setClassificationType(FaceDetector.ALL_CLASSIFICATIONS)</li>
<li>Android Internet Access</li>
<li>Google Play Services: com.google.android.gms:play-services-vision:9.4.0</li>
<li>import android.hardware.Sensor to configure sensor</li>
</ul>
<br>
<h3>Demo (Input/Output)</h3>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/photoView.jpeg" width="250" height="500" >
<p><b>Image Display Page:</b> This shows the image display page and the input photo has the annotated dots around the face detected.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/PhotoViewResults.jpeg" width="250" height="500" >
<p><b>Photo Results Page:</b> This shows the results from the Image Display. As can be noted, it contains the probability for smile, left eye open, and right eye open. Since there is a smile, the probability is 0.9543. Also both eyes are open, and that is why they are significantly high at 0.9156 and 0.6910</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/FaceTracker.jpeg" width="250" height="500" >
<p><b>Video Viewer:</b> As can be noted, this shows live video and the results at the same time. The results show probability for smile, left eye open, and right eye open. It has a hard time identifying the eyes since the eyes are not open wide enough. Smile probability is high.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/StepTracker1.jpeg" width="250" height="500" >
<p><b>Step Tracker 1:</b> This shows the step tracker when i take one step after clicking "Start". The accelerometer works by sensing shaking of the device.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/StepTracker2.jpeg" width="250" height="500" >
<p><b>Step Tracker 2:</b> This shows the step tracker after walking down the hall. The accelerometer works by sensing shaking of the device.</p>
<br>
<h3>Implementation</h3>
<p>There was a GitHub and code that was available from Google that I used to complete the lab (see references). Since code from online API templates and project were acceptable in previous labs, as long as unique input was utilized, I decided to use the template from the MobileVision reference, which was a GitHub project. See references below for more detail. As a result, I used that GitHub and link in order to write the Lab. Most of the code in my labs was from that API available from Google. I modified it to allow for statistics for the API as well as my own input to accomodate the requirements of the lab<a href="https://github.com/googlesamples/android-vision/tree/master/visionSamples">https://github.com/googlesamples/android-vision/tree/master/visionSamples</a>. As a result, the majority of the code in my application came from the GitHub project that was available for the Mobile vision API and template. For the step tracker, I implemented it and used it with the Accelerometer sensor (see references for source on step tracker). </p>
<br>
<p>This shows the eye and smile results</p>
<code>
#Code used for the eye and smile results
smileView = (TextView)  findViewById(R.id.textView);
        reyeView = (TextView)  findViewById(R.id.textView2);
        leyeView = (TextView)  findViewById(R.id.textView3);
        Intent intent = getIntent();
        String rightEye = intent.getStringExtra("REye");
        String leftEye = intent.getStringExtra("LEye");
        String smile = intent.getStringExtra("Smile");
        smileView.setText("Smile probabilility: " + smile);
        reyeView.setText("Right Eye open: " + rightEye);
        leyeView.setText("Left Eye open: " + leftEye);

</code>
<br>
<p>This shows how I obtained the smile and eye data from the face.</p>
<code>
 Face face = faceArray.valueAt(0);

            float smile = face.getIsSmilingProbability();
            float left1 = face.getIsLeftEyeOpenProbability();
            float right1 = face.getIsRightEyeOpenProbability();
            Log.i("Smile", String.valueOf(smile));
            Log.i("Left Eye", String.valueOf(left1));
            Log.i("Right Eye", String.valueOf(right1));
            leftEye = String.valueOf(left1);
            rightEye = String.valueOf(right1);
            smileMain = String.valueOf(smile);
            for (int i = 0; i < faceArray.size(); ++i) {
                for (Landmark landmark : face.getLandmarks()) {
                    int cx = (int) (landmark.getPosition().x * scale);
                    int cy = (int) (landmark.getPosition().y * scale);
                    canvas.drawCircle(cx, cy, 10, paint);
                }
            }
</code>
<p>This shows the video being drawn as canvas as well as smile and eye results being obtained using Google Face API.</p>
<code>
// Draws a circle at the position of the detected face, with the face's track id below.
        float cx = translateX(face.getPosition().x + face.getWidth() / 2);
        float cy = translateY(face.getPosition().y + face.getHeight() / 2);
        float smile = face.getIsSmilingProbability();
        float left1 = face.getIsLeftEyeOpenProbability();
        float right1 = face.getIsRightEyeOpenProbability();
        Log.i("Smile", String.valueOf(smile));
        Log.i("Left Eye", String.valueOf(left1));
        Log.i("Right Eye", String.valueOf(right1));

        averageSmile2.add(smile);
        canvas.drawCircle(cx, cy, FACE_POSITION_RADIUS, mFacePositionPaint);
        canvas.drawText("id: " + getId(), cx + ID_X_OFFSET, cy + ID_Y_OFFSET, mIdPaint);
       //Log.i("Photo", getId());


        // Draws an oval around the face.
        float xOffset = scaleX(face.getWidth() / 2.0f);
        float yOffset = scaleY(face.getHeight() / 2.0f);
        float left = cx - xOffset;
        float top = cy - yOffset;
        float right = cx + xOffset;
        float bottom = cy + yOffset;
        canvas.drawOval(left, top, right, bottom, mBoxPaint);
        canvas.drawText("Smile: " + String.valueOf(smile),top,top,mIdPaint);
        canvas.drawText("Left Eye: " +String.valueOf(left1),top,left,mIdPaint);
        canvas.drawText("Right Eye: " + String.valueOf(right1),top,right,mIdPaint);
</code>
<p>This shows the code I added to utilize the sensors for the accelerometer in the Step Tracker</p>
<code>
// TODO: 1. Get an instance of the SensorManager and assign it to the variable 'sensorManager'
        sensorManager = (SensorManager)getSystemService(SENSOR_SERVICE);
        sensor = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
                    //Also get an instance of approriate sensor and assign it the variable 'sensor'
        //TODO: 2. Create an instance of StepDetector &assign it to variable 'simpleStepDetector' and register a listener on it
        simpleStepDetector = new StepDetector();
        simpleStepDetector.registerListener(this);
        //TODO: 3. Get the views from the activity_main.xml and assign to variables 'TvSteps','BtnStart','BtnStop' variables suitably
                //
                //
        TvSteps = (TextView) findViewById(R.id.tv_steps);
        BtnStart = (Button) findViewById(R.id.btn_start);
        BtnStop = (Button) findViewById(R.id.btn_stop);
</code>
<br>
<h3>Deployment</h3>
<p>I wrote my code in Android Studio. I used the samples available in the GitHub (see references) for Google MobileVision. This contained the Google Face API. 
I also used the sensor features from the Android application.
I then imported my libraries and set my layouts. I then deployed my code in GitHub. 
Android Studio is where I did most of my execution for Android development in this Lab.
I then deployed the application onto my own Android device. I also deployed three different applications one for the image display (photo viewer), one for the bonus part of live video, and another application for step tracker. In the source coude they are designated as: PhotoViewer, VideoViewer, and StepCounter. Again, templates and APIs were mainly used and are noted in the references below.</p>
<br>
<h3>Limitations</h3>
<li>
Android Device may not contain features and sensors to do either the accelerometer for the step tracker or the MobileVision features.</li>
<li>The Android MobileVision was too much to deploy and implement. Had to use the template that the MobileVision link recommended (see references).</li>
<br>
<h3>Links</h3>
<ul>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab5/Source">Source Code</a></li>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab5/Documentation">Documentation</a></li>
</ul>
<br>
<h3>References</h3>
<p><b>Google MobileVision: </b>I referred to Google Mobile Vision Documentation as well as the Face API. Documentation is on the Google web page. <a href="https://developers.google.com/vision/">https://developers.google.com/vision/</a></p>
<p><b>Step Counter Pedometer Resource: </b>I referred to this resource in order to do the Step Counter. <a href="http://www.gadgetsaint.com/android/create-pedometer-step-counter-android/amp/">http://www.gadgetsaint.com/android/create-pedometer-step-counter-android/amp/</a></p>
<p><b>Google MobileVision GitHub App Template: </b>I referred to the templates in this GitHub in order to complete the Lab. A majority of the code for the apps came from these templates.<a href="https://github.com/googlesamples/android-vision/tree/master/visionSamples">https://github.com/googlesamples/android-vision/tree/master/visionSamples</a></p>
<p><b>Google MobileVision Detect Tutorial: </b>I referred to this website and associated projects in order to complete the Lab. A majority of the code for the apps came from these templates.<a href="https://developers.google.com/vision/android/detect-faces-tutorial">https://developers.google.com/vision/android/detect-faces-tutorial</a></p>


