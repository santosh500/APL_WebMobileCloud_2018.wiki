<h1>Android Project 3 Wiki</h1>
<hr>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Objective</h3>
<p>Learn and implement advanced Android features including TextToSpeech/SpeechToText and SQLite.</p>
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
<li>import android.speech.tts.TextToSpeech</li>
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
<p><b>Speak Definition</b> This shows the definition of what the user recorded, being spoken back to the user using Text To Speech, after clicking the "DEFINITION" button.</p>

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
<p>This shows how the application searches for the proper definition in the database for corresponding course. It passes in a parameter, which i called as "number" in the function to speak back the definition using TextToSpeech.</p>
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
<h3>Deployment</h3>
<p>I wrote my code in Android Studio. I then imported my libraries and set my layouts. I used my own Android device to test and implement my project since the Android emulator doesn't have certain features such as voice and record features.I then deployed my code in GitHub. Android Studio is where I did most of my execution for Android development in this Lab.</p>
<br>
<h3>Limitations</h3>
<li>The Google/Android speech API has a lot of limitations in terms of TextToSpeech. From a grammatical and pronunciation perspective it is significantly limited in comparison to other voice interaction products such as Amazon Alexa or Apple Siri.</li>
<li>Hard to implement relative layouts.</li>
<br>
<h3>Links</h3>
<ul>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab6/Source">Source Code</a></li>
<li><a href="https://github.com/santosh500/APL_WebMobileCloud_2018/tree/master/Lab6/Documentation">Documentation</a></li>
</ul>
<br>
<h3>References</h3>
<p><b>SpeechToText Documentation: </b>I referred to TextToSpeech/SpeechToText. <a href="https://developer.android.com/reference/android/speech/RecognizerIntent">https://developer.android.com/reference/android/speech/RecognizerIntent</a></p>
<p><b>Android SQLite Documentation: </b>I referred to Android SQLite Documentation on the website.<a href="https://developer.android.com/reference/android/database/sqlite/package-summary">https://developer.android.com/reference/android/database/sqlite/package-summary</a></p>
<p><b>Recognizer Intent Setup and Reference: </b>I referred to this website on how to setup Recognizer Intent.<a href="https://stackoverflow.com/questions/41124290/android-action-recognize-speech-intent-never-finishes-after-long-speech">https://stackoverflow.com/questions/41124290/android-action-recognize-speech-intent-never-finishes-after-long-speech</a></p>

<p><b>Android Lecture 5 and 6 Source Code for </b> I reused code and concepts from the Lecture 5 (SQLite) and Lecture 6 (Speech/Text) source code that was provided for the In-Class and Use case.</p>
<br>

