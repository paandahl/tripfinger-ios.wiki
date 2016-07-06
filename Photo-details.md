Photos needs to be available in the following formats:

Full-screen-view: 16:9 or 4:3 with boxes

List-view: 4:3

Swiper-card: 3:4

The 4:3 aspect ratio is set as the basic one because it makes it easier to find images that work OK in both portrait and landscape orientation.

They will be compressed with https://tinyjpg.com/.  Smallest size is achieved by compressing a big version, then rescale it. It gives a slightly more corrupted version than the other way around, but significantly smaller file size. (Tested with Preview as rescaler).

## How to make screenshots for App Store

1. Run iPhone 6S Plus-simulator and take a screen shot
2. Upload it to launchkit.io, prepare, and download jpg

Make sure ImageMagick is installed. For each image:

1. convert original.jpg 5.5-inch-iPhone.png
2. convert 5.5-inch-iPhone.png -resize 750x1334\! 4.7-inch-iPhone.png
3. convert 5.5-inch-iPhone.png -resize 640x1136\! 4.0-inch-iPhone.png
4. convert 4.0-inch-iPhone.png -crop 640x960 3.5-inch-iPhone.png 

The last step results in two files. The one with the "-0.png"-extension is the one you want.