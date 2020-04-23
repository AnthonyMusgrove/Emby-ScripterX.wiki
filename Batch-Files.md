<b>Batch Files</b>

A Windows Batch File is a great way to receive information from your Windows Emby Server Instance.  They're easy to write and understand.  Let's see how it works;

Batch Files are interpreted by the system using the Command Prompt (or cmd.exe); so when you're referring to a Batch File within the Scripter-X configuration, your interpreter will be 'cmd' (note, you do not have to include .exe).

Let's check out one of the examples in our repository; [playback.bat](https://github.com/AnthonyMusgrove/Emby-ScripterX/blob/master/ExampleScripts/BatchFiles/playback.bat).


<b>Playback.bat</b>
```
REM Parameters expected:  <action:start/stop> %username% %device.name% %item.id% %item.name%
@echo Playback %1 : User: %2 on device %3 media: [ID: %4] %5 >> D:\embyscripts\playback.log

```

This script is designed to be executed by Scripter-X on the Playback events - <i>onPlayBackStart</i> and <i>onPlayBackStopped</i>, which are events within Emby that are fired when a user begins to play, or stops playing a particular media item on your Emby Server.

Place playback.bat in your scripts folder that we created in the introduction, for this example, we will place the script in <b>d:\embyscripts\</b>

Now open your Emby Server Dashboard, and scroll the left-hand menu down and click on <b>Scripter-X → Actions</b>.

On the Actions interface, scroll down the events list until you find <b>onPlaybackStart</b> - and click the + (plus) icon to add a new Action for this event.

Your new Action should now be visible and ready to edit.  At this stage, nothing has been saved to your Emby Server, and won't be until you edit the Action.  Your Action at this stage should look like this:

```
Run [script] using [interpreter]
[parameters]
```

Now click the pencil (edit) icon on your new Action, and you'll see your action's settings will become editable.

In the 'Script' text-box, this is where you will direct Scripter-X to your batch file (or powershell, bash, etcetera).

For Scripter-X to be able to run your script using the command-prompt interpreter, we must prefix this text-box with ```/c``` which tells the command-prompt that you're specifying a command that it should run on the commandline.

So in the <b>```Script```</b> text-box, enter the following: ```/c d:\embyscripts\playback.bat```

Now we need to specify an interpreter - in this case, we want to use the Command Prompt to execute our script - so in the <b>```Interpreter```</b> text-box, enter the following: ```cmd```

Now we will need to specify some parameters.  Parameters in Scripter-X are essentially extra pieces of information that you wish to provide to the script being called, for example you may wish to send the script the name of the media being played, or who is playing it, or what device it's being played on.

Parameters can be anything - and can include 'tokens' that are exposed by Scripter-X that can be used to extract information from Emby Server.

In our example script, playback.bat, we can see that the expected parameters are in the format: ```<action:start/stop> %username% %device.name% %item.id% "%item.name%"```

<action:start/stop> is simply a text label that you can define as anything you wish - but for this example in onPlaybackStart, lets set this to '```STARTED```'.

%username% will be substituted for the username of the User who caused this Event to fire.

%device.name% will be substituted for the name of the device that the user (above) was on that caused this Event to fire.

%item.id% is the database identifier for the particular media item that the user (above) started to play on their device.

"%item.name%" is the name of the particular media item that the user (above) started to play.

You should notice here that %item.name% is placed in double-quotes (" ").  This is important in this example, as it groups all words within this variable as a single parameter being sent to the batch file, such that %5 (parameter 5) in the batch file will contain the entire title of the media being played.

So in the ```Parameters``` text-box, place the following :-

```STARTED %username% %device.name% %item.id% "%item.name%"```

The batch file will receive these parameters by means of:

%1 - STARTED
%2 - value substituted for %username%
%3 - value substituted for %device.name%
%4 - value substituted for %item.id%
%5 - value substituted for %item.name%

When you've finished adding these values to your new Action, click the 'Tick' next to the Parameters text-box, and you should see 'Settings Saved'.

Congratulations - you've now created your first Scripter-X Action.

<b>IMPORTANT:</b> Batch files require 'execute' permission for them to be called by Scripter-X.  To set this permission, right click your batch file (playback.bat), click properties.  Click the Security tab, and click 'Edit'.

Click 'Add' and in the Object name box, type 'Everyone' - this will give EVERYONE who can login to your server permission to be able to execute this batch file.  Tick 'Allow' under 'Full Control' and click Apply, OK and OK.

You can now test your Action by opening your Emby Media Player of choice and begin playing a media item (Movie, TV, etcetera).

The batch file essentially pipes the parameters from Emby into a textfile within the same directory as your playback.bat script - called playback.log, as shown below:

```
@echo Playback %1 : User: %2 on device %3 media: [ID: %4] %5 >> D:\embyscripts\playback.log
```

If your action executed correctly, you should see a newly created textfile called playback.log - and if you open it you should see something similar to:

```Playback STARTED : User: Anthony on device Chrome media: [ID: 592] "The Son Also Draws"```

If you don't, you can check your Emby Server log for troubleshooting information - simply search the EmbyServer log for 'ScripterX'.
