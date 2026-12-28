Drop your vertical reel videos here (MP4, WebM, or MOV), for example:
  1.mp4
  2.mp4
  3.mp4
  4.mp4
  5.mp4
  6.mp4

Then open ../index.html, find the REEL_DECK array near the top of the <script>,
and add the file path to the matching reel's `video` field:
  video: "assets/reels/1.mp4"

Once added, every reel automatically plays continuously on a seamless muted loop
(with auto-resume if paused or when returning to the tab) inside:
  - the 3D WebGL helix ribbon
  - the 3x2 featured reel grid
  - the full 9:16 vertical reel preview modal
