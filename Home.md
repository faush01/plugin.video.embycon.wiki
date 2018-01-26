[size=5][b]What is EmbyCon[/b][/size]

EmbyCon is a Kodi addon that allows you to browse and play back your Movie and TV Shows from your Emby media server.

It can play items directly from your file share if you have your paths set up correctly or also using Direct HTTP streaming or HTTP Transcode streaming at a bitrate and resolution you set.

[size=5][b]Installing EmbyCon[/b][/size]
 
You can install the EmbyCon Addon from the official Kodi addon repository. 
 
 - Open Kodi
 - Select Add-on from the main menu
 - Select "Download" at the bottom of the Add-on menu
 - Select "Video add-ons"
 - Select "EmbyCon" from the video add-on list
 - Select "Install"
 
https://youtu.be/224zVA-T7fw
 
[size=5][b]Beta (Test) Version[/b][/size]
 
If you want to try the beta test version you can download the following zip and then in Kodi under Addons select install from ZIP and install the Beta Repository
 
[url=https://embydata.com/downloads/addons/xbmb3c/kodi-beta-repo/repository.beta.emby.kodi-1.0.5.zip]https://embydata.com/downloads/addons/xbmb3c/kodi-beta-repo/repository.beta.emby.kodi-1.0.5.zip[/url]
 
Once the Beta Repository is installed in Kodi you can select Install addon from repository and select the "Emby Beta Repository", under video add-ons select EmbyCon.
 
[size=5][b]A Little History[/b][/size]

The current Emby for Kodi addon has had a number of iterations over the years, it goes back a long way, all the way back to XBMB3C which was based on a Plex addon from that era.

One Year anniversary (10/24/2014):
[url=https://emby.media/one-year-of-developing-xbmb3c.html]https://emby.media/one-year-of-developing-xbmb3c.html[/url]

So that gives it a starting date of around October 2013. The release post form @xnappo:
[url=https://emby.media/community/index.php?/topic/2108-xbmb3c-media-browser-addon-for-xbmc/]https://emby.media/community/index.php?/topic/2108-xbmb3c-media-browser-addon-for-xbmc/[/url]

And the first initial commit to the original XBMB3C:
[url=https://github.com/MediaBrowser/MediaBrowser.Kodi/commit/6e3b8b0525d065c8359cf4c986161de12551f3f7]https://github.com/MediaBrowser/MediaBrowser.Kodi/commit/6e3b8b0525d065c8359cf4c986161de12551f3f7[/url]

Over time we switch from using the server interaction for each directory view to using the built in Kodi DB and a sync method to keep the Emby and Kodi DBs in sync. We also changed the name from XBMB3C to Emby for Kodi.

All in all the addon is so much better than it was back then, it has a lot of features and the integration with the Kodi DB makes it fast. There have been some outstanding devs on the project over this time and the quality and quantity of work they have been able to achieve is very impressive. What has impressed me the most is the collaboration here on the forum the team has kept up.

The only draw back for me that has cropped up is perhaps the complexity and for lack of a better word, weight of the addon. With each new feature that was added more code, more complexity and more weight was added. In this case the initial sync of data I am considering as weight, time spent on setting up and configuration.

Yes the addon is great and I use it on a daily basis, it works and works very well. However I want options.

I want a light weight addon with a cut back feature set, simple setup and simple install. I dont want it to take over the Kodi DB and I want it to just work to play back my collection. I would also love it to be in the official Kodi repo.

With all of this in mind a went back to a project I had on the go a few years back, it was using an early cut of the original XBMB3C addon way back from the day it was just a simple display and playback addon.
In September 2014 I cut a new addon from the even then old source of the addon we had at that time. This was a simple addon with a simple goal, display media items from Emby and allow a user to play them back.

I have now update that addon and renamed it to EmbyCon, it uses the old server client approach to display media items you have on your Emby server and allows you to play them back.
 
[size=5][b]Double Prompt for Resume[/b][/size]
 
Unfortunately this is an issue with the way the addon works and integrates with Kodi, the only way around this is to set the default select action for videos in the Kodi settings.
[LIST=1]
[*]In Kodi under on the Settings page select "Media Settings"[/*]
[*]Then on the left select "Video"[/*]
[*]On the right select "Default select action"[/*]
[*]Then select either "Resume" or "Show information"[/*]
[/LIST]
With either of these you will still get the Addon resume question but you will not get the built in Kodi resume one.
 
[size=5][b]Home Screen Integration[/b][/size]
 
Due to the fact this addon does not populate the built in Kodi database none of the built in home screen widgets work by default. This is because Kodi does not know about your content.
 
There are two ways to fix this, one way is to use a Kodi Skin that allows you to set up custom menu items and select video addon targets, this means you can set up a customised menu to allow you to select you movies from Emby. The Kodi Titan is a great example of this.
 
The other way is to edit the skin home screen file directly.
 
[size=5][b]Editing the Default Skins (Estuary) Home Screen (Adding Emby Menu Items)[/b][/size]
 
For the default Skin (Estuary) we can do this by adding custom menu items to the home screen, this requires editing the default skin Home.xml file. The easiest way to do this is use the packaged Home.xml file that comes with the EmbyCon addon.
 
In 2 simple commands you can create a copy of the default skin and update it to use the packaged Home screen Home.xml file that comes with the EmbyCon addon.
 
The following is for Kodi 17.3
 
Libreelec
Log into Libreelec and run the following commands and then restart Libreelec.
[code=auto:0]cp -r /usr/share/kodi/addons/skin.estuary /storage/.kodi/addons
cp /storage/.kodi/addons/plugin.video.embycon/resources/skins/skin.estuary/xml/Home-17.6.xml /storage/.kodi/addons/skin.estuary/xml/Home.xml[/code]
Windows
[code=auto:0]xcopy /S /Y "c:\Program Files (x86)\Kodi\addons\skin.estuary\*" "%APPDATA%\Kodi\addons\skin.estuary\"
xcopy /Y "%APPDATA%\Kodi\addons\plugin.video.embycon\resources\skins\skin.estuary\xml\Home-17.6.xml" "%APPDATA%\Kodi\addons\skin.estuary\xml\Home.xml"[/code]
https://www.youtube.com/watch?v=ueukOCfDgm8
 
[size=5][b]Setup the Titan skin and menus[/b][/size]
 
 - Install EmbyCon addon
 - Install Titan skin
 - Set menu to single row (Optional)
 - Turn on "smart shortcuts" for favourties in Titan skin settings
 - Add favourites for EmbyCon menu items (press the 'C' key to bring up the items context menu)
 - Restart Kodi
 - Add new menu items to Titan
 - Add Widgets to the menu items
 
https://www.youtube.com/watch?v=swxQd50XlK4

