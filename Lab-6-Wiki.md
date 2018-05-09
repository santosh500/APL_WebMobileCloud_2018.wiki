<h1>Android Lab 3</h1>
<hr>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Objective</h3>
<p>Learn Advanced Android features including TextToSpeech/SpeechToText and SQLite.</p>
<br>
<h3>Features</h3>
<ul>
<li>Interactive Course dictionary application</li>
<li>Application has four courses: Python, Deep Learning, Android Programming, and Web</li>
<li>User records definition of the course and can hear the definition.</li>
<li>User can also re-record the definition</li>
<li>Speech interaction functionality using Speech to text</li>
<li>Store definition in SQLite database</li>
</ul>
<br>
<h3>Configuration</h3>
<ul>
<li>import android.database.Cursor</li>
<li>import android.speech.RecognizerIntent</li>
<li>import android.speech.tts.TextToSpeech<li>
<li>import android.database.sqlite.SQLiteDatabase</li>
<li>Different layouts (Relative, Constraint)</li>
<li>Android Internet Access Permission</li>
</ul>
<br>
<h3>Demo (Input/Output)</h3>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab6/Documentation/Screenshot_20180508-020133.png" width="250" height="500" >
<p><b>General Page</b> This shows a general page of the application.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab6/Documentation/Screenshot_20180508-020455.png" width="250" height="500" >
<p><b>Record Feature</b> This shows the recording of the definition for an example "Python" using SpeechToText feature called RecognizerIntent. I recording the first sentence from the <a href="https://en.wikipedia.org/wiki/Python_(programming_language)">Python Wikipedia page</a>. I clicked on the "RECORD" button</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab6/Documentation/Screenshot_20180508-020311.png" width="250" height="500" >
<p><b>Display Definition</b> This displays the definition of what the user recorded by displaying it on the screen using Speech to Text.</p>
<img src="https://github.com/santosh500/APL_WebMobileCloud_2018/blob/master/Lab6/Documentation/Screenshot_20180508-020311.png" width="250" height="500" >
<p><b>Speak Definition</b> This shows the defintion of what the user recorded, being spoken back to the user using Text To Speech, after cliking the "DEFINITION" button.</p>

<h3>Implementation</h3>
<p>RecognizerIntent (SpeechToText) code for user to record the course definition</p>
<code>
public void startVoiceInput() {
        Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
        intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);
        intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE, Locale.getDefault());
        intent.putExtra(RecognizerIntent.EXTRA_PROMPT, "Hi");
        try {
            startActivityForResult(intent, REQ_CODE_SPEECH_INPUT);
        } catch (ActivityNotFoundException a) {

        }
    }
</code>
<br>
<p>This shows how the database is created.</p>
<code>
public void onCreate(SQLiteDatabase db) {

        //fill this method to create the database table
        // use the constants provided above

        db.execSQL(SQL_CREATE_ENTRIES);
    }
</code>
<br>
<p>This shows how an entry is updated. This was used more than create, since it is only the course definitions that need change so they have to be updated.</p>
<code>
public void update(int id, String name, String category){

        ContentValues values = new ContentValues();
        values.put(COLUMN_NAME, name);
        values.put(COLUMN_TEXT, category);

        // Get rowid to update that row
        String whereClause = COLUMN_ID + " = ?";
        String[] args = { String.valueOf(id) };

        SQLiteDatabase db = getReadableDatabase();
        int count = db.update(
                TABLE_NAME,
                values,
                whereClause,
                args);
    }

</code>
<br>
<p>This shows how the application searches for the proper definition in the database for corresponding word. It passes in a parameter, which i called as "number" in the function.</p>
<code>
public void searchDatabase(int number)
    {
        Cursor cursor = sqlLiteDB.retrieve();


        if (cursor.moveToFirst()) {
            do {
                if(cursor.getInt(0)==number)
                {
                    toSpeech.speak(cursor.getString(1),TextToSpeech.QUEUE_FLUSH,null);
                }


                Log.i("MainString",cursor.getInt(0) + ", " + cursor.getString(1) + ", " + cursor.getString(2));

            }while (cursor.moveToNext());
        }
    }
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

