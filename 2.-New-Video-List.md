# How to Create New Video List

To create a new Video List you should go to "Components"->"YoutubeGallery"->"Video Lists" and click "New" button. Then fill in the form and adjust settings according to your preferences. Or add the video links only and leave the setting by default.

![](https://joomlaboat.com/oxfordsms/images/youtube/video_links.gif)

# What type of links I can put into "List of video links" box?

You may mix different video sources:

Youtube Video, Youtube Playlist (User Uploads, Favorites, Standard Feeds), Youtube Search, Vimeo, Vimeo User Uploads, Daily Motion, Yahoo Video, Break.com, own3d.tv, and College Humor.

Example:

http://www.youtube.com/watch?v=baLkXC_qWJY - to display a single video
http://www.youtube.com/watch?v=H1wXsygQTVA&feature=related - a single video as well
http://www.youtube.com/playlist?list=PL5298F5DAD70298FC&feature=mh_lolz - youtube playlist
http://www.youtube.com/user/designcompasscorp - videos uploaded by a particular user
http://vimeo.com/5759428 - a single Vimeo video
http://vimeo.com/user13484491 - a Vimeo user videos
http://www.dailymotion.com/video/xrcy5b - Daily Motion
youtubestandard:video_feed - standard youtube feed (options see below)

# Standard youtube video feeds
Possible "video_feeds"

top_rated - Top rated
top_favorites - Top favorites
most_viewed - Most viewed
most_shared - Most shared
most_popular - Most popular
most_recent - Most recent
most_discussed - Most discussed
most_responded - Most responded
recently_featured - Recently featured
on_the_web - Trending videos

# Custom Titles, Descriptions, and Thumbnails

You can set your own title, description, thumbnail, and "Special Parameters" for each video.

Use this link syntax to set custom parameters: video link,"title","description","imageurl","special_parameters","start second"

If you want to set your own title, description, and thumbnail image for the video the link should look like this:

`http://www.youtube.com/watch?v=baLkXC_qWJY,"Write here Title","Write here description","images/customthumbnail.jpg"`

or in case you don't want to change description, leave it blank, and keep the comma. Example:
`http://www.youtube.com/watch?v=baLkXC_qWJY,"Video Title",,"images/customthumbnail.jpg" `

# Special parameters

Special parameters are used with youtube playlists, standard video feeds, and user uploads and favorites.

Purpose: to sort the list, to limit or to extend the number of videos in playlist.

Use this link syntax to set special parameters:
_video link,"title","description","imageurl","max-results=NUMBER,start-index=NUMBER,orderby=FIELD_NAME"_

Example:
`http://www.youtube.com/user/designcompasscorp,,,,"max-results=100,orderby=published"`

# Start Second

Values: A positive integer. This parameter causes the player to begin playing the video at the given number of seconds from the start of the video. Note that similar to the seekTo function, the player will look for the closest keyframe to the time you specify. This means sometimes the play head may seek to just before the requested time, usually no more than ~2 seconds.

# End Second

Values: A positive integer. This parameter specifies the time, measured in seconds from the start of the video, when the player should stop playing the video. Note that the time is measured from the beginning of the video and not from either the value of the start player parameter or the startSeconds parameter, which is used in YouTube Player API functions for loading or queuing a video.