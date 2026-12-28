# SplitLoad

[По-русски](README.ru.md)

A Chrome extension that downloads a file over several connections at once and puts it in the right folder.

![The SplitLoad list with four downloads, and the small panel that shows one of them](images/main-en.png)

Some servers limit the speed of each connection. SplitLoad opens several, and each one brings its own part of the file. If your own internet is the limit, it won't get any faster. If a server can't send a file in parts, Chrome downloads it the usual way.

## What it's like to use

Click links as you always do. SplitLoad takes the file over from Chrome and sorts it by type: archives in one folder, documents in another, video in a third. When a new type turns up, it asks where to put it and can remember your answer.

Need a dozen files from one page? Right-click it, pick "Choose links to download" and tick the ones you want.

<p>
  <img src="images/new-type-en.png" width="49%" alt="SplitLoad asks for a folder for a .blend file">
  <img src="images/links-en.png" width="49%" alt="A list of the links on a page, all ticked">
</p>

You can pause a download and go on later. If the connection drops, SplitLoad tries again by itself. Set a speed limit, and a big file won't take the whole line. To leave a file to Chrome, hold Delete while you click the link.

## Helper for Windows

SplitLoad works without it. With the helper, downloads keep going after you close Chrome, and while Chrome is open a small panel in the corner of the screen shows how they are doing. It also opens up to 32 connections per file, where Chrome often stops at 6.

It needs 64-bit Windows 10 or 11.

## Install

SplitLoad isn't out yet. The links to the extension and the helper will be here as soon as it is in the Chrome Web Store.

## Good to know

- I get none of your data. There is no server of mine, no account and no statistics. The [privacy policy](PRIVACY.md) says what SplitLoad uses and why.
- Chrome's Safe Browsing doesn't check files that the helper saves. Windows still marks them as downloaded from the internet and warns about unknown programs.
- It doesn't download video from streaming sites.

Something broken or missing? [Open an issue](https://github.com/Arkanoidvfx/SplitLoad/issues). The source code isn't published here.
