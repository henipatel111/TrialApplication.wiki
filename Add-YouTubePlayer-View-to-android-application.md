# Steps to add YouTube API to the project
***

###  Steps to register your app for using YouTube APIs
1.  Sign in to the [Google Developer Console](https://console.developers.google.com).
1.  Create a new Project.
1.  Enable the API and Services.
1.  Select **YouTube Data API** from Library > YouTube APIs.
1.  Add credentials for your Project.

    (For adding credentials to your project, In the sidebar on the left, select **Credentials**. Then create 
    whichever credentials are appropriate for your project as the API supports two types of credentials: 
    1)OAuth 2.0  and 2)API keys)
    Here for my application I am creating API keys credentials.

    See the [Creating API Keys](https://developers.google.com/youtube/android/player/register#Create_API_Keys) 
    section for information about creating an API key.

    **reference taken :** [https://developers.google.com/youtube/android/player/register](https://developers.google.com/youtube/android/player/register)

### Steps to add YouTube API to your Android PRoject
1. Download YouTube Player API from [developer.google.com](https://developers.google.com/youtube/android/player/downloads/)

1. Extract that Bundle and from that directory copy the `YouTubeAndroidPlayerApi.jar `file.
1. Put that jar file into your MyApplication > app > libs directory.
1. Now make sure that in your build.gradle file below dependency is there:
   ```
   dependencies { 
    compile fileTree(dir: 'libs', include: ['*.jar'])
   //... other dependencies
   }
   ```
1. Now `Sync` the project.

Now your project is ready to use YouTube API.

> For sample example i referred the this site :[http://stacktips.com/tutorials/android/youtube-android-player-api-example](http://stacktips.com/tutorials/android/youtube-android-player-api-example)
