<h1>Lab 3</h1>
<hr>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Objective</h3>
<p>Incorporate NodeJS, MEAN Stack, Twitter client, and D3.js</p>
<br>
<h3>Features</h3>
<ul>
<li>YouTube API</li>
<li>Twitter Extract</li>
<li>D3 visualization</li>
</ul>
<br>
<h3>Configuration</h3>
<ul>
<li>YouTube setup Client for API</li>
<li>Node JS setup</li>
<li>Twitter Client Setup</li>
<li>D3 Setup (Used Source code from Lecture 6)</li>
<li>RESTful Services</li>
</ul>
<br>
<h3>Demo (Input/Output)</h3>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab3/Documentation/Problem1a.PNG"/>
<p><b>YouTube Page</b> This is the a general page for the YouTube.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab3/Documentation/Problem1b.PNG"/>
<p><b>YouTube Page: Output</b> This shows when I look up the word: "PlayStation".</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab3/Documentation/Problem2a.PNG"/>
<p><b>Twitter Friends Output</b> This shows the result when I execute the Twitter friends for the user "realDonaldTrump"</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab3/Documentation/Problem2b.PNG"/>
<p><b>Twitter Friends JSON</b> This shows the JSON for the Twitter friends. <b>I added this manually</b>.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab3/Documentation/Problem2d.PNG"/>
<p><b>Twitter Friends: D3</b> This shows the Twitter Freinds for "realDonaldTrump" which was inputted from the JSON. <b>I used the source code from Lecture 6 to do this</b>.</p>
<br>
<h3>Implementation</h3>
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
<p><b>Example of Angular JS</b> This code snippet shows that JS that takes the input values for registration.</p>

<br>
<h3>Deployment</h3>
<p>The code was executed in Webstorm to create the code. The code was then added to Github and committed. The code was then pushed to my Github account. The code was in the Source folder, and the images and documentation was in the Documentation folder.</p>
<br>
<h3>Limitations</h3>
<p>This was good experience, it could have helped to use more angular and to use different folders and pages than using it as one.</p>
<br>
<h3>Links</h3>
<ul>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab2/Source">Source Code</a></li>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab2/Documentation/images">Documentation</a></li>
</ul>
<br>
<h3>References</h3>
<p><b>W3Schools: </b>I referred to W3 Schools for help and references to complete my lab. This included carousel for bootstrap, html and js elements, as well as AngularJS features. General link is <a href="https://www.w3schools.com/">https://www.w3schools.com/</a></p>
<p><b>BBC News API: </b>I referred to BBC API to help finish the lab. This also included documentation. General link is <a href="https://newsapi.org/s/bbc-news-api">https://newsapi.org/s/bbc-news-api</a></p>
