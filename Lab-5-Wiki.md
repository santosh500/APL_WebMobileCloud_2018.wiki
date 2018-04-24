<h1>Android Lab 2</h1>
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
<p><b>Photo Viewer Page:</b> This shows the photo viewer page and the input photo has the annotated dots around the face it detected.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/PhotoViewResults.jpeg" width="250" height="500" >
<p><b>Photo Results Page:</b> This shows the results. As can be noted, it contains the probability for smile, left eye open, and right eye open.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/FaceTracker.jpeg" width="250" height="500" >
<p><b>Video Viewer:</b> As can be noted, this shows live video and the results. The results show probability for smile, left eye open, and right eye open.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/StepTracker1.jpeg" width="250" height="500" >
<p><b>Step Tracker 1:</b> This shows the step tracker when i take one step after clicking "Start". The accelerometer works by sensing shaking of the device.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/StepTracker2.jpeg" width="250" height="500" >
<p><b>Step Tracker 2:</b> This shows the step tracker after walking down the hall. The accelerometer works by sensing shaking of the device.</p>
<br>
<h3>Implementation</h3>
<p>There was a GitHub and code that was available from Google that I used to complete the lab (see references). As a result, I used that GitHub and link in order to write the Lab. Most of the code in my labs was from that API available from Google. I modified it to allow for statistics for the API <a href="https://github.com/googlesamples/android-vision/tree/master/visionSamples">https://github.com/googlesamples/android-vision/tree/master/visionSamples</a>. As a result, the majority of the code in my application came from the GitHub project that was available for the Mobile vision API For the step tracker, I implemented it and used it with the Accelerometer sensor. </p>
<code>
GoogleSignInOptions gso = new GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
                .requestEmail()
                .build();

        mGoogleApiClient = new GoogleApiClient.Builder(this)
                .enableAutoManage(this /* FragmentActivity */,this)
                .addApi(Auth.GOOGLE_SIGN_IN_API, gso)
                .build();
</code>
<br>
<p>This shows how I demonstrated the sign out feature</p>
<code>
Auth.GoogleSignInApi.signOut(mGoogleApiClient).setResultCallback(
                new ResultCallback<Status>() {
                    @Override
                    public void onResult(Status status) {

                    }
                });
</code>
<br>
<p>This shows how I demonstrated login page for intents, and using putExtra to transfer text.</p>
<code>
Intent loginPage = new Intent(RegisterPage.this, Login.class);
        loginPage.putExtra("username",username.getText().toString());
        loginPage.putExtra("password",password.getText().toString());
        loginPage.putExtra("firstname",firstName.getText().toString());
        loginPage.putExtra("lastname",lastName.getText().toString());
        startActivity(loginPage);
</code>

<br>
<h3>Deployment</h3>
<p>I wrote my code in Android Studio. I used the samples available in the GitHub (see references) for Google MobileVision. This contained the Google Face API. 
I also used the sensor features from the Android application.
I then imported my libraries and set my layouts. I then deployed my code in GitHub. 
Android Studio is where I did most of my execution for Android development in this Lab.
I then deployed the application onto my own Android device.</p>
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


