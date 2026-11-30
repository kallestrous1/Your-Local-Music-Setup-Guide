# Your-Local-Music-Setup-Guide
Non-tech user oriented guide on how to set up jellyfin, tailscale, and mobile music streaming. (100% free)

# What you'll get
Via this setup you essentially get "Spotify" but for the music you own on your computer or laptop. Although you miss out on some of spotify's cool discovery algorithms, this app does come with built in access to radio channels worldwide. 

The way this works is you set up a "server" on your computer via jellyfin. When you install jellyfin you'll point it at a specific folder (or set of folders). Now any device on the same wifi as your server has access to these songs and can download them just as you would on spotify or apple music. But what if you don't want to download your entire library onto your phone? This is where tailscale comes in. Tailscale sets up a private pretend "wifi" that you can add your devices to. This way, even when you're using mobile data, or you're not at home, your devices can connect via tailscale. 

# What you need
A computer/laptop with music on it. 
The device on which you'd like to listen to this music (probably a smart phone)

## Step one
Install tailscale on your computer: https://tailscale.com/download 
Just download the installer and create an account when prompted.

## Step two
Download the tailscale app on your phone and log in to the same account.

## Step three
Install Jellyfin on your computer: https://jellyfin.org/downloads/server
Follow the installation steps and point it at your music folder. If you don't have one yet you can create any empty folder, ideally where you plan on saving your music. 

## Step four
Download a mobile app to play this music on your phone. 

> Jellyfin has its own app for this called ***FinAmp***. Note that this version does not come with radio access
> Personally I wasn't the biggest fan of their interface and used their open source code to create my own version of the app called ***Camilla***. 
> Naturally I prefer my own version, which has a spotify-style UI and radio integration using https://www.radio-browser.info/  API(another cool community project). 
> It doesn't really matter, at its core they're the same app (built by the lovely FinAmp creators and open source contributors using JellyFin).

When you first open the app it'll prompt you for a server address, and depending on your wifi it might even detect your server automatically, ***but that's not what you're looking for***. Instead, open tailscale on your computer and find the IP address associated with your computer, this is what you'll enter into that field. Give it a second and your server's name should show up, click on it and login using your jellyfin account, now you should see your library on the app!
