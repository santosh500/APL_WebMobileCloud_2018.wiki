<h1>Android Lab 1</h1>
<hr>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Objective</h3>
<p>Learn Android Basics as well as Google Auth 2.0 Sign In.</p>
<br>
<h3>Features</h3>
<ul>
<li>Sign-In Feature</li>
<li>Manual Sign-Up Feature</li>
<li>Google Sign-In/Sign-Out Feature</li>
<li>Index Page</li>
<li>Home Page<</li>
<li>Settings Page<</li>
<li>Help Page<</li>
</ul>
<br>
<h3>Configuration</h3>
<ul>
<li>Google Sign-In Auth 2.0</li>
<li>Different layouts (Relative, Constraint)</li>
<li>Android Nougat</li>
<li>Android Internet Access</li>
<li>Google Play Services: play-services-maps:10.2.4</li>
<li>Google Auth Services: play-services-auth:10.2.4</li>
</ul>
<br>
<h3>Demo (Input/Output)</h3>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab4/Documentation/img/SignUp.PNG" width="250" height="500" >
<p><b>Sign-In Page</b> This is the Sign-In page for the implementation.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab4/Documentation/img/SignUp.PNG" width="250" height="500" >
<p><b>Sign-Up Page</b> This is the Sign-Up page for the implementation. I signed up as Paul Charles for first and last name. I also used username "santosh" and password "password". As a result, it takes this information from the Sign-Up class to the Sign-In class using Intent.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab4/Documentation/img/SignInFail.PNG" width="250" height="500" >
<p><b>Sign-In Fail Page</b> This shows a failed sign-in when using the correct username: "santosh", but the wrong password: "pass".</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab4/Documentation/img/SignInGoogle.PNG" width="250" height="500" >
<p><b>Sign-In Google A</b> This shows me logging into the app using the Google Auth 2.0 sign in.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab4/Documentation/img/SignInGoogle2.PNG" width="250" height="500" >
<p><b>Sign-In Google B</b> This shows me logging into the app using the Google Auth 2.0 sign in, with another account. It redirects to the Google Sign-in application Intent.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab4/Documentation/img/IndexPage.PNG" width="250" height="500" >
<p><b>Successful Login: Index Page</b> After a successful login with username: "santosh" and password: "password", the application redirects me to the Index Page.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab4/Documentation/img/HomePage.PNG" width="250" height="500" >
<p><b>Home Page</b> This shows the Home Page, it also shows my first name in the welcome title.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab4/Documentation/img/HelpPage.PNG" width="250" height="500" >
<p><b>Help Page</b> This shows the Help Page, it just shows generic information for help.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab4/Documentation/img/SettingsPage.PNG" width="250" height="500" >
<p><b>Settings Page</b> This shows the Settings Page, it just shows generic information for settings.</p>
<br>
<h3>Implementation</h3>
<p>This shows how I implemented the Google Sign In part. I used the Android documentation on Google.com. I used a library, which is shown in the references below: https://developers.google.com/identity/sign-in/android/</p>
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
<p>The code was executed in Webstorm to create the code. I then committed the code to GitHub. I impletmented the code on my GitHub online. The code was is currently in the Source folder. All images and documenation is in the Documentation folder.</p>
<br>
<h3>Limitations</h3>
<li>This could have been easier to implement the D3 Library for Node. Because of that, I had to split it in two parts and to manually move the JSON code to the Lecture 6 Source code for D3.js.</li>
<li>Node JS isn't very easy to add third party libraries</li>
<li>YouTube is hard to implement video customization</li>
<br>
<h3>Links</h3>
<ul>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab3/Source">Source Code</a></li>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab3/Documentation/images">Documentation</a></li>
</ul>
<br>
<h3>References</h3>
<p><b>Android Sign-In Documentation: </b>I referred to Android Sign-In Documentation on the Google web page. <a href="https://developers.google.com/identity/sign-in/android/">https://developers.google.com/identity/sign-in/android/</a></p>
<p><b></b>For the YouTube Data feature, this was source code used in this was from an online resource. I utilized that in my YouTube page. It was assumed that "top-trending" was a sign of highest view count.Therefore view count was used as the parameter.  A YouTube Data API key was obtained from the Google Developers console. <a href="https://github.com/FriesFlorian/ViralVideos">https://github.com/FriesFlorian/ViralVideos</a></p>
<p><b>Credentials (API Key) for YouTube Mashup Application</b></p>
<p>API Key: AIzaSyAI_byjzhHQ3cXcpe70aXDjNVNgl1CCe-k</p>
<p>**API was enabled in settings on Google Developers Console. </p>
<p><b>Lecture 6 Source Code for D3: </b>I referred to Lecture 6 Source Code Use Case to integrate the D3 to the JSON from the Twitter friends.</p>
<p><b>Twitter Developer Console: </b>Twitter API was used to implement this and I got my credentials from this. <a href="https://developer.twitter.com/en/apply/user">https://developer.twitter.com/en/apply/user</a></p>
<p><b>Twitter NPM Package: </b>Twitter NPM Package was used to query and obtain information for the RESTful Service. <a href="https://www.npmjs.com/package/twitter">https://www.npmjs.com/package/twitter</a></p>

<br>
<
