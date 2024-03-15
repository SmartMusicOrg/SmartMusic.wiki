### The guide matches specific Android and gradle versions and may differ in the exact action needed to be done.

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#getting-started">Getting Started</a></li>
    <li><a href="#spotify-dashboard">Spotify Dashboard</a></li>
    <li><a href="#adding-spotify-app-remote-library">Spotify App Remote Library</a></li>
    <li><a href="#versioning">Versioning</a></li>
    <li><a href="#using-spotify-in-android">Using Spotify In Android</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

## Getting Started
<p> 
  The first step is to browse to <a href="https://developer.spotify.com/documentation/android">Spotify Android Sdk</a>.<be>
  There you can find The Spotify guide to establish the connection to Spotify and links to 
  <a href="https://spotify.github.io/android-sdk/auth-lib/docs/"> Auth-lib documentation</a> | 
  <a href="https://spotify.github.io/android-sdk/app-remote-lib/docs/"> App-remote documentation</a> .
</p>

## Spotify Dashboard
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
      <img width="719" alt="Spotify's dashboard view" src="https://github.com/SmartMusicOrg/SmartMusic/assets/126776819/37545e33-6ede-42e3-8b78-fd52a3de3ed6"/>
    </li>
    <li>
      Scroll down and click the edit button.
    </li>
    <li>
      In the "Redirect URI" section enter `com.example.<your-application-name>://callback`
    </li>
    <li>
      In the "Which API/SDKs are you planning to use?"  section mark the 'web API' and 'Android' options.
    </li>
    <li>
      In the "Android packages" section enter your package and a suitable sha256 code.<br>
      Enter com.example.<your-application-name> to package name field.<br>
      For generating sha256 code for your project open the Android studio > gradle tab (on the right side) and click the Execute Gradle Task 
      button:<br>
      <img width="520" alt="gradle show" src="https://github.com/SmartMusicOrg/SmartMusic/assets/126776819/7027030f-740f-4029-ba42-e9b9e07f44a5"/> 
      <br>
      In the Gradle windows that opened put signing Report and press Enter:<br>
      <img width="548" alt="image" src="https://github.com/SmartMusicOrg/SmartMusic/assets/126776819/a430f197-858b-4509-9be6-d42a3dab5dbe">
    </li>
  </ol>
</p>

## Adding Spotify App Remote Library
<p>
  In this section, you can find detailed instructions on how to start using the App-Remote library.<br>
  The guide is suitable for certain versions of the project (Android Studio Iguana | 2023.2.1, AGP(gradle) 8.3.0), but it also gives a general idea of 
  the usage for any versions as well.
</p>

<p>
to be continued
</p>



