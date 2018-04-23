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
<p><b>Sign-In Page</b> This is the Sign-In page for the implementation.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/PhotoViewResults.jpeg" width="250" height="500" >
<p><b>Sign-Up Page</b> This is the Sign-Up page for the implementation. I signed up as Paul Charles for first and last name. I also used username "santosh" and password "password". As a result, it takes this information from the Sign-Up class to the Sign-In class using Intent.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/FaceTracker.jpeg" width="250" height="500" >
<p><b>Sign-In Fail Page</b> This shows a failed sign-in when using the correct username: "santosh", but the wrong password: "pass".</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/StepTracker1.jpeg" width="250" height="500" >
<p><b>Sign-In Google A</b> This shows me logging into the app using the Google Auth 2.0 sign in.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab5/Documentation/StepTracker1.jpeg" width="250" height="500" >

<br>
<h3>Implementation</h3>
<p>There was a GitHub and code that was available from Google that I used to complete the lab. As a result, I used that GitHub and link in order to write the Lab. Most of the code in my labs was from that API available from Google. I modified it to allow for statistics for the API <a href="https://github.com/googlesamples/android-vision/tree/master/visionSamples">https://github.com/googlesamples/android-vision/tree/master/visionSamples</a>. As a result, the majority of the code in my application came from the GitHub project that was available for the Mobile vision API For the step tracker, I implemented it and used it with the Accelerometer sensor. </p>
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
<p>I wrote my code in Android Studio. I then imported my libraries and set my layouts. I then deployed my code in GitHub. Android Studio is where I did most of my execution for Android development in this Lab.</p>
<br>
<h3>Limitations</h3>
<li>Utilizing Android Studio was a tedious process. Also the SDK would throw errors because of inconsistencies across versions.</li>
<li>Understanding layouts was hard.</li>
<br>
<h3>Links</h3>
<ul>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab4/Source">Source Code</a></li>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab4/Documentation/img">Documentation</a></li>
</ul>
<br>
<h3>References</h3>
<p><b>Android Sign-In Documentation: </b>I referred to Android Sign-In Documentation on the Google web page. <a href="https://developers.google.com/identity/sign-in/android/">https://developers.google.com/identity/sign-in/android/</a></p>
<p><b>My Previous Lab 4 from ASE</b> I used code from a previous lab that I did for Advanced Software Engineering course last semester (Fall 2017). <a href="https://github.com/santosh500/CS5551_PaulCharles_labassignments/wiki/Lab-4-Wiki">https://github.com/santosh500/CS5551_PaulCharles_labassignments/wiki/Lab-4-Wiki</a></p>
<p><b>XML and Design Integration for buttons and text input</b> Code derived for XML and View Design integration was from this video series. <a href="https://www.youtube.com/watch?v=oVlOXPKV-JU">https://www.youtube.com/watch?v=oVlOXPKV-JU</a></p>
<p><b>Custom Listview help Video</b> Code derived for Custom ListView integration was from this video series. <a href="https://www.youtube.com/watch?v=_YF6ocdPaBg">https://www.youtube.com/watch?v=_YF6ocdPaBg</a></p>
<p><b>Google Developers Sign In Code for (GitHub Resource)</b> GitHub reference I used to help with the Google Sign-in. <a href="https://github.com/googlesamples/google-services/blob/master/android/signin/app/src/main/java/com/google/samples/quickstart/signin/SignInActivity.java#L51-L55">https://github.com/googlesamples/google-services/blob/master/android/signin/app/src/main/java/com/google/samples/quickstart/signin/SignInActivity.java#L51-L55</a></p>
<br>

