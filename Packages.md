### Packages

Packages give you the opportunity to develop packages for Scripter X for others to install and use.   And very soon, there will be a Packages catalog available that you'll be able to search for, and install community packages, straight from your Emby Administration Console.

A package is written in Javascript.   A Package requires 3 things - 1)  a PackageInfo.json file, 2) a Package.js file, and 3) both these files zipped up together in a .ZIP file.

PackageInfo.json provides vital information about your package to ScripterX.  It's format is as follows :-

`{
    "Id":            "scripterx.package.example",
    "Name":         "Example Package",
    "Description":    "An example package for the ScripterX package system.",
    "Author":        "Anthony Musgrove",
    "Email":        "anthony@emby-scripterx.info"
}`

Package.js is the javascript file for your package - where all your code exists.    This is the fun bit.

Some important things to know about your script:

- When your package is initialised by ScripterX (on installation, and on server startup), a function in your Package.js is executed.  It is called _package_init():

`function _package_init() {
//do something here on package startup
}`

- Your script can subscribe to ANY of the ScripterX events, by adding a function with the name _EventName, for example, if you wish to subscribe your package to the onAuthenticationFailed event, you'd simply enter:

`function _onAuthenticationFailed(context)
{
//do something here when someone fails to authenticate to emby.
}`

*** Note, the parameter for these functions is context, which is the context of the event call.  It contains all the information regarding token values, etc, that you have full access to.   For example, to get the username of the attempted failed authentication, you could use :-

`function _onAuthenticationFailed(context)
{
var attempted_username = context.Token("%username%").value;
}`

- Same goes for any of the other events, events being:

onAuthenticationFailed, onAuthenticationSuccess, onLibraryScanComplete, onMediaItemAdded, onMediaItemRemoved, onMediaItemUpdated,
onPlaybackStart, onPlaybackStopped, onScheduledTask, onSessionEnded, onSessionStarted, onCameraImageUploaded, onLiveTVRecordingStart,
onLiveTVRecordingEnded, onScheduledTaskStart, onScheduledTaskEnded, onMediaItemAddedComplete, onPlaybackProgress

- To log output from your package to the Emby server log, you can utilise the ScripterX.Log functions, they are :-

`ScripterX.Log.Info("Add an Info log entry to emby server log.");
ScripterX.Log.Error("Add an Error log entry to emby server log.");`

- If you need timers, ScripterX has timers.   You can simply create, delete, start, restart or stop a timer by using the following Timers commands :

Create a timer that only elapses once, but can be restarted manually after its elapsed, by using .createOnce:

`ScripterX.Timers.createOnce("myTimer", 5000, "tmrMyTimer_Elapsed", null);`

or, create a timer that elapses every interval, without having to be restarted, by using .createRepeating:

`ScripterX.Timers.createRepeating("myRepeatingTimer", 10000, "tmrMyRepeatingTimer_Elapsed", null);`

- When your timer elapses, it will call the function set in as your callback.  For example, when my timer elapses, it will call the following function:

`function tmrMyTimer_Elapsed(timer_name, timer_interval, objects)
{
//do something here when my timer elapses, the timer's name is given here too.
//timer name is needed to start, stop, restart, delete etc.
}`
 
- ScripterX supports webhook posts right from your javascript, you can perform a webhook post by using the ScripterX.Web functions, for example, in my _onPlaybackStart function, I want to post to a webhook every time someone starts playing a movie or TV show on my server, I can do this by:

`function _onPlaybackStart(context)
{
    /* Send a webhook when (someone) plays (something) */
    var api_url = "https://myapi.url.com";
    
    var playback_info = {};
    
    playback_info.itemId = context.Token("%item.id%").value;
    playback_info.itemName = context.Token("%item.name%").value;
    
    playback_info.userName = context.Token("%username%").value;
    playback_info.deviceName = context.Token("%device.name%").value;

    playback_info.serverName = context.Token("%server.name%").value;
    
    playback_info.memo = playback_info.userName + " is playing " + playback_info.itemName + " on device " + playback_info.deviceName + " from server " + playback_info.serverName;
    
    ScripterX.Web.Post(api_url, JSON.stringify(playback_info));
}`
 
- Once you've created your Package zip file for distribution, you can install it on your Emby server by using the Emby Scripter-X package installer interface, as shown below:

- While you're testing your package, you don't have to keep uninstalling and reinstalling your package to test and debug.  Simply install your package ONCE, then navigate to your Emby data directory, find ScripterX, then find Packages, then find the folder labelled with your package's assigned installationId.  Inside this directory, you'll notice Package.js.  Make changes directly to this file, then go back into your Emby administration panel and click the 'Reload' icon next to your package listed in your 'Installed Packages' panel.  The reload icon is next to the uninstall/delete icon.   If you wish to uninstall a package, simply click the trashbin, then confirm by clicking 'Really Uninstall?' 

There is MUCH, MUCH more to come, but for now this will get people going.   There are other function groups that I am going to implement including Library searching and Item manipulation, User manipulation and searching, among many, many other functionality. 

Please enjoy, and as always, any comments, feedback, suggestions are MUCH MUCH appreciated.