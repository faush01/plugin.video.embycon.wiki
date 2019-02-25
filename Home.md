### **What is EmbyCon?**

EmbyCon is a Kodi add-on that allows you to browse and play back media from your Emby media server.

It can play items directly from your file shares, using HTTP direct streaming or HTTP Transcode streaming at a bitrate and resolution you set.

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
 
If you want to try the beta test version you can download the following zip and then in Kodi under Add-ons select install from ZIP and install the Beta Repository
 
http://kodi.emby.media/
 
Once the Beta Repository is installed in Kodi you can select Install add-on from repository and select the "Emby Beta Repository", under video add-ons select EmbyCon.
 
### **A Little History**

The current Emby for Kodi add-on has had a number of iterations over the years, it goes back a long way, all the way back to XBMB3C which was based on a Plex add-on from that era.

One Year anniversary (10/24/2014):

https://emby.media/one-year-of-developing-xbmb3c.html

So that gives it a starting date of around October 2013. The release post form @xnappo:

https://emby.media/community/index.php?/topic/2108-xbmb3c-media-browser-addon-for-xbmc/

And the first initial commit to the original XBMB3C:

https://github.com/MediaBrowser/MediaBrowser.Kodi/commit/6e3b8b0525d065c8359cf4c986161de12551f3f7

Over time we switch from using the server interaction for each directory view to using the built in Kodi DB and a sync method to keep the Emby and Kodi DBs in sync. We also changed the name from XBMB3C to Emby for Kodi.

The addon is so much better than it was back when it started, it has a lot of features and the integration with the Kodi DB makes it fast. The only draw back for me is the complexity. With each new feature that was added more code, more complexity and more overhead was added. I wanted a light weight quick to set up option.

With this in mind a went back to a project I had started a few years back, it was using an early cut of the original XBMB3C add-on way back from the day it was just a simple display and playback add-on.
In September 2014 I cut a new add-on from the original source. This was a much simple add-on with a simple goal, display media items from Emby and allow a user to play them back. I called the add-on EmbyCon.

### **Home Screen Integration**
 
Due to the fact this add-on does not populate the built in Kodi database none of the built in home screen widgets work by default. This is because Kodi does not know about your EmbyCon add-on content.
 
There are a few ways to fix this, one way is to use a Kodi Skin that allows you to set up custom menu items and select video add-on targets, this means you can set up a customised menu and widgets to allow you to view and select your media from Emby.
 
Another way is to use the EmbyCon skin Cloner add-on, this will clone the default skin and add some menu items for you Emby Movies and TV Shows.
https://emby.media/community/index.php?/topic/58367-embycon-estuary-skin-cloner/

Or you could use the Embuary kodi skin that has built in support for the EmbyCon add-on.
https://emby.media/community/index.php?/topic/49724-support-thread-embuary-a-emby-kodi-skin/


