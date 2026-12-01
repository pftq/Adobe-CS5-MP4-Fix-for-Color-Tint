# Adobe CS5 MP4 Fix for Color Tint
Fixes bugged MP4 handling for old Adobe Premiere CS3, CS4, CS5 that introduces a slight pink color tint / color drift to all imported videos and exported videos.

I still own permanent copies of Adobe CS3/CS4/CS5 from before they switched to subscription model with CC.  Those versions do not handle modern MP4s correctly and introduce a slight pink tint on import.  For the longest time, that was the only reason for me to have to upgrade to Adobe CC.  

The issue is caused by Adobe defaulting the color profile of MP4s to Rec.601 - the fix is having it default to Rec.709 (which most modern MP4s use).  The tricky part was figuring out how to get the decoder to do that, and in the end, it was easier to redirect the decoding process to FFmpeg (free-open source library).  I ended up re-using a lot of the FFmpeg playback logic I've been using in my recent video tools, and I took it a step further to speed up MP4 playback in general as well.

A second issue is that exported MP4s are Rec.601 but do not specify it or (in the case of setting to High profile) incorrectly claim to be 709 when they're not.  I include a second tool for fixing exported MP4s (will look at fixing the actual exporter directly later).

I mainly built this for CS5, which is what I use currently, but the same approach should work for CS3 and CS4, which I also included variations for as a subfolder.  Let me know if it doesn't work (I haven't tested).

Instructions:
1. Download and unzip: https://github.com/pftq/Adobe-CS5-MP4-Fix-for-Color-Tint/releases/tag/20261129
2. Right-click Install.cmd and Run as Administrator.

It should fix any  projects that already have MP4 as well.

The bug is long documented for many years:
- https://community.adobe.com/questions-529/color-hue-shift-after-export-in-after-effects-cs5-not-gamma-problem-how-to-fix-64445
- https://community.adobe.com/questions-529/color-shifts-when-rendering-to-h-264-blu-ray-56320
- https://www.dvxuser.com/threads/different-color-in-pp-cs5-why-different-than-vegas-and-players.229361/
- https://www.wiggler.gr/2012/02/27/bt-601-and-bt-709-compatibility/index.html

Credits:
- FFmpeg, video and audio decoding, scaling, and color conversion.
- PyAV, Python bindings for FFmpeg.
- NumPy, frame and audio buffer processing.
- Python, bundled decoder runtime.
- Adobe Premiere Pro CS5 SDK, importer interfaces used to build the PRM plug-ins.

Not affiliated with or endorsed by Adobe. Third party license notices are included in the download’s Licenses folder.
