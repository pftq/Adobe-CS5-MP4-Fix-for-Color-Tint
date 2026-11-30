# Adobe CS5 MP4 Importer Fix for Pink Color Tint
Fixes bugged MP4 handling for old Adobe Premiere CS3, CS4, CS5 that introduces a slight pink color tint to all imported videos.

I still own permanent copies of Adobe CS3/CS4/CS5 from before they switched to subscription model with CC.  Those versions do not handle modern MP4s correctly and introduce a slight pink tint on import.  For the longest time, that was the only reason for me to have to upgrade to Adobe CC.  The fix was surprisingly simple - just updating the PRM file Adobe uses for importing MP4 to match modern specs and default unspecified color profiles to Rec.709 instead of 601.

I mainly built this for CS5, which is what I use currently, but the same approach should work for CS3 and CS4, which I also included variations for as a subfolder.

Instructions:
1. Download and unzip:
2. Right-click Install.cmd and Run as Administrator.

It should fix any  projects that already have MP4 as well.

