### Button profile images not showing<br>
(Addressed in v0.2)
Try:<br>
1. Examine the Twitch_Qt4/img_cache/ folder for image files. If there are little to no files, please create and issue report.
2. If only a select few buttons are not showing, this is most likely a problem with the filename of the image. Twitch_Qt4 knows to associate an image to a streamer given the filename of the image. If the file starts with numbers, or anything but the streamers name, it will default to the placeholder image. To fix this, rename the file to the streamer's username such as summit1g.png. (But retain the current file extension.)