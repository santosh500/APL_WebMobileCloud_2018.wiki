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
<p>This shows how I implemented the Google Part. I used a library, which is shown in the references below</p>
<code>
<!--This shows how I impleted the YouTube. I used a library, which is shown in the references below-->
<span class="notranslate"><p><b>Please enter a word to YouTube</b></p></span>
    <!--****THIS CODE IS TAKEN AND REFERENCED FROM: https://www.w3schools.com/howto/howto_google_translate.asp-->

    <div class="input">
        <span class="notranslate">Enter word: </span><input class="form-control  input-sm" id="word" ng-model="word.option"></input>
        <br/><br/>
    </div>
</div>

   <br><br>
    <span class="notranslate"><p><b>Click the button "Search YouTube" to see the top-trending YouTube video</b></p></span>
<div>
    <div>
        <form action="#">
            <span class="notranslate">
          <input type="submit" value="Search YouTube" class="btn btn-danger">&nbsp&nbsp&nbsp&nbsp<img id="ytImage" src="youtube.jpg"/></span>
        </form>
        <div id="results"></div>
    </div>
</div>
</code>
<br>
<p>This shows how I did the Twitter friend extraction</p>
<code>
var myJSON = JSON.stringify(tweets);
        var obj = JSON.parse(myJSON);
        var mainVal = obj.users;
        mainArray = mainVal;
        module.exports.myArray = mainArray;
        for(i=0; i<mainVal.length; i++)
        {
            console.log(mainVal[i].screen_name);
            var server=http.createServer(function(req,res){
                res.writeHead(mainVal[i].screen_name, {'Content-Type': 'text/html'});
                var myReadStream = fs.createReadStream(_dirname + '/index.html', 'utf8');
                myReadStream.pipe(res);
            });

        }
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
<p><b>W3Schools: </b>I referred to W3 Schools for help and references to complete my lab. This included carousel for bootstrap, html and js elements, as well as AngularJS features. General link is <a href="https://www.w3schools.com/">https://www.w3schools.com/</a></p>
<p><b>YouTube Data API Source Code (parts of this code was used in my assignment, a reference is made in my source code)</b>For the YouTube Data feature, this was source code used in this was from an online resource. I utilized that in my YouTube page. It was assumed that "top-trending" was a sign of highest view count.Therefore view count was used as the parameter.  A YouTube Data API key was obtained from the Google Developers console. <a href="https://github.com/FriesFlorian/ViralVideos">https://github.com/FriesFlorian/ViralVideos</a></p>
<p><b>Credentials (API Key) for YouTube Mashup Application</b></p>
<p>API Key: AIzaSyAI_byjzhHQ3cXcpe70aXDjNVNgl1CCe-k</p>
<p>**API was enabled in settings on Google Developers Console. </p>
<p><b>Lecture 6 Source Code for D3: </b>I referred to Lecture 6 Source Code Use Case to integrate the D3 to the JSON from the Twitter friends.</p>
<p><b>Twitter Developer Console: </b>Twitter API was used to implement this and I got my credentials from this. <a href="https://developer.twitter.com/en/apply/user">https://developer.twitter.com/en/apply/user</a></p>
<p><b>Twitter NPM Package: </b>Twitter NPM Package was used to query and obtain information for the RESTful Service. <a href="https://www.npmjs.com/package/twitter">https://www.npmjs.com/package/twitter</a></p>

<br>
<
