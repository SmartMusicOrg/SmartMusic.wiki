### The guide matches specific Android and gradle versions and may differ in the exact action needed to be done.

<p> The first step is to browse to <a href="https://developer.spotify.com/documentation/android">Spotify Android Sdk</a>.<br>
There you can find The Spotify guide to establish the connection to Spotify and links to 
<a href="https://spotify.github.io/android-sdk/auth-lib/docs/"> Auth-lib documentation</a> | 
<a href="https://spotify.github.io/android-sdk/app-remote-lib/docs/"> App-remote documentation</a> .</p>

## Spotify dashboard
<p>
Let's talk about the Spotify Dashboard, as mentioned, in 
<a href="https://developer.spotify.com/documentation/web-api/tutorials/getting-started#create-an-app">Spotify's Getting Started guide</a>
, before you can start using Spotify API you need to have a Spotify Account and app in the Spotify dashboard.<br>
</p>

### The obvious question is how to define the application 👇

<p>
<ol>
<li> 
Browse to Spotify's Dashboard by clicking your user in the top right menu toggle > Dashboard 
</li>
<li>
In the dashboard click on your application > click on the settings button and you should get to a screen like this:
<img width="719" alt="Spotify's dashboard view" src="https://github.com/SmartMusicOrg/SmartMusic/assets/126776819/37545e33-6ede-42e3-8b78-fd52a3de3ed6">
</li>
<li>
Scroll down and click the edit button.
</li>
<li>
In the "Redirect URI" section enter `com.example.<your-application-name>://callback
</li>
<li>
In the "Which API/SDKs are you planning to use?"  section mark the 'web API' and 'Android' options.
</li>
<li>
In the "Android packages" section you need to enter your package and a suitable sha256 code.<br>
Enter com.example.<your-application-name> to package name field.
</li>
<li></li>
</ol>
</p>

<p>
to be continued
</p>

