A LITTLE WORLD FOR ZOOOOIEEE 🌻

ADD PHOTOS AND VIDEOS IN CODE (FOR VERCEL)
1. Open the assets folder.
2. Put your four photos there, named photo1.jpg, photo2.jpg, photo3.jpg, photo4.jpg.
3. Put your videos there, named video1.mp4 and video2.mp4.
4. Optional: add background music named background.mp3.
5. Deploy the whole zooiie_love_website folder to Vercel (not just index.html).

If you want different filenames or formats, open index.html and edit the MEDIA
object near the beginning of the script:
  photos: ["assets/photo1.jpg", ...]
  videos: ["assets/video1.mp4", ...]
  music: "assets/background.mp3"

The photo and video file chooser controls have been removed. Media is loaded
directly from the files included in the website, so everyone opening the
Vercel link can see the same media.

You can still edit the memory captions and letter directly on the page.
The site is static and does not upload visitors' files or collect data.

NOTE: Music playback generally requires the visitor to tap the Music button
because browsers block autoplay with sound.
