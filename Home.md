### **What is EmbyCon?**

EmbyCon is a Kodi addon that allows you to browse and play back your media from your Emby media server.

It can play items directly from your file shares or using HTTP direct streaming or HTTP Transcode streaming at a bitrate and resolution you set.

### **Installing EmbyCon**
 
You can install the EmbyCon Addon from the official Kodi addon repository. 
 
 - Open Kodi
 - Select Add-on from the main menu
 - Select "Download" at the bottom of the Add-on menu
 - Select "Video add-ons"
 - Select "EmbyCon" from the video add-on list
 - Select "Install"

Watch the Youtube Video

[![Youtube Video](https://img.youtube.com/vi/224zVA-T7fw/0.jpg)](https://www.youtube.com/watch?v=4FvZ2cZndiY)
 
### **Beta (Test) Version**
 
If you want to try the beta test version you can download the following zip and then in Kodi under Addons select install from ZIP and install the Beta Repository
 
https://embydata.com/downloads/addons/xbmb3c/kodi-beta-repo/repository.beta.emby.kodi-1.0.5.zip
 
Once the Beta Repository is installed in Kodi you can select Install addon from repository and select the "Emby Beta Repository", under video add-ons select EmbyCon.
 
### **A Little History**

The current Emby for Kodi addon has had a number of iterations over the years, it goes back a long way, all the way back to XBMB3C which was based on a Plex addon from that era.

One Year anniversary (10/24/2014):

https://emby.media/one-year-of-developing-xbmb3c.html

So that gives it a starting date of around October 2013. The release post form @xnappo:

https://emby.media/community/index.php?/topic/2108-xbmb3c-media-browser-addon-for-xbmc/

And the first initial commit to the original XBMB3C:

https://github.com/MediaBrowser/MediaBrowser.Kodi/commit/6e3b8b0525d065c8359cf4c986161de12551f3f7

Over time we switch from using the server interaction for each directory view to using the built in Kodi DB and a sync method to keep the Emby and Kodi DBs in sync. We also changed the name from XBMB3C to Emby for Kodi.

The addon is so much better than it was back when it started, it has a lot of features and the integration with the Kodi DB makes it fast. There have been some outstanding devs on the project over this time and the quality and quantity of work they have been able to achieve is very impressive. What has impressed me the most is the collaboration here on the forum the team has kept up.

The only draw back for me that has cropped up is the complexity. With each new feature that was added more code, more complexity and more overhead was added.

Yes the addon is great, however I wanted a light weight quick to set up option.

With this in mind a went back to a project I had started a few years back, it was using an early cut of the original XBMB3C addon way back from the day it was just a simple display and playback addon.
In September 2014 I cut a new addon from the original source of the addon we had at that time. This was a simple addon with a simple goal, display media items from Emby and allow a user to play them back.

I have now update that addon and renamed it to EmbyCon, it uses the old server client approach to display media items you have on your Emby server and allows you to play them back.
 
### **Home Screen Integration**
 
Due to the fact this addon does not populate the built in Kodi database none of the built in home screen widgets work by default. This is because Kodi does not know about your content.
 
There are a few ways to fix this, one way is to use a Kodi Skin that allows you to set up custom menu items and select video addon targets, this means you can set up a customised menu to allow you to select you movies from Emby.
 
Another way is to use the EmbyCon skin Cloner add-on, this will clone the default skin and add some menu items for you Emby Movies and TV Shows.

Or you could use the Embuary skin that has built in support for EmbyCon out if the box.


