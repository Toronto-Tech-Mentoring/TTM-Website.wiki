## Blobs not appearing in background of cards:
Commit : 4b45d433970f7d3a42d7cae870938797ee8105c1
Branch: dghazi/card-blobs
The background blobs for the images in the "How are we different" section of the about us page is now fixed.

No clue why they didn't appear in the first place. I noticed, for some reason, if the background SVGs were located in the "about-us/How-are-we-different" folders, something strange would happen and they would disappear.

I also noticed that having a "hyphen" in the folder name (i.e about-us as opposed to aboutUs) also caused the background blobs to disappear. The images would render fine, but the background blobs would not. Again, makes no sense to me.

I was trying to find a logical solution, but couldn't so I created a new folder which only has the background SVGs and now they appear with no issues.

Lastly, I know the plan is to create a new folder for the landing page and to move some of the existing files there/update it with new files, but I wanted to clear this ticket first before moving on to updating the rest of the landing page.