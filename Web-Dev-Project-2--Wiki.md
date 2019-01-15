<h1>Web Dev Project 2  Wiki</h1>
<hr>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Objective</h3>
<p>Learn HTML, css, bootstrap, Angular JS, AJAX, REST Technologies and JS. The main projects are to create a login, register, and a news page using the BBC source code. The second project is to create a tic-tac-toe game using Angular JS.</p>
<br>
<h3>Features</h3>
<ul>
<li>Login Page</li>
<li>Register Page</li>
<li>News (Home) Page</li>
<li>Tic Tac Toe Game</li>
</ul>
<br>
<h3>Configuration</h3>
<ul>
<li>HTML</li>
<li>JavaScript</li>
<li>CSS</li>
<li>BootStrap</li>
<li>Angular JS</li>
<li>Jquery</li>
<li>RESTful Services</li>
</ul>
<br>
<h3>Demo (Input/Output)</h3>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem1RegisterPage.PNG"/>
<p><b>Registration Page</b> This is the filled registration page. It goes to the next page.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem1LoginPage.PNG"/>
<p><b>Login Page</b> Can be utilized using username: santosh1000 and password: password</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem1BBCPage.PNG"/>
<p><b>News Page (blank)</b> This is a blank News Page</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem1RegisterPagea.PNG"/>
<p><b>News Page: Output</b> This is the output of the News page for the search "philadelphia eagles".</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem1RegisterPageb.PNG"/>
<p><b>News Page: Output 2</b> This is the second output of the News page for the search "philadelphia eagles".</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem1RegisterPagec.PNG"/>
<p><b>News Page: Source search</b> This is the search result for source: BBC news</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem1RegisterPaged.PNG"/>
<p><b>News Page: Source search 2</b> This is the second search result for source: BBC news</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem2board.PNG"/>
<p><b>Tic-Tac-Toe: Board</b> This is the empty board of the game</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem2Play.PNG"/>
<p><b>Tic-Tac-Toe: Play</b> This is the users playing the game.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem2Stale.PNG"/>
<p><b>Tic-Tac-Toe: Tie</b> This is the game when it is a tie.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab2/Documentation/img/Problem2Win.PNG"/>
<p><b>Tic-Tac-Toe: Win</b> This is a user winning the game.</p>
<br>
<h3>Implementation</h3>
<code>
$("#regBtn").click(function(){
                var username = $('#uname').val()
                var password = $('#pass').val();
                var name = $('#name').val()
                var email = $('#email').val();
                var number = $('#number').val();
                if(username=="" || password=="" || name=="" || email=="" || number=="")
                {
                    $("#warning").html('<h3>Please fill in all fields</h3>');
                    console.log("failure");
                }
                else
                {
                    console.log("success");
                    window.location='login.html'
                }
            });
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
