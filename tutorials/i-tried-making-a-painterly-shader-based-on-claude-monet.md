---
title: I Tried Making a Painterly Shader Based on Claude Monet
source: YouTube
url: https://www.youtube.com/watch?v=_VEUioLmyPI
author: Yusef28
ingested: 2026-12-05
ue_version: "[PENDING]"
tags: []
extraction_status: pending
frames_dir: tutorials/frames/i-tried-making-a-painterly-shader-based-on-claude-monet/
frame_count: 0
frame_status: pending-selection
uncertainty_frames: []
---

# I Tried Making a Painterly Shader Based on Claude Monet

**Source:** [YouTube](https://www.youtube.com/watch?v=_VEUioLmyPI)
**Author:** Yusef28
**Duration:** 11m25s | 11 section(s)

---

## Raw Data (for Claude Code extraction)

Frames are not captured yet. Read the timestamped transcript below, pick moments
that actually show a technique/result worth a still (not blind percentages —
even within a named chapter, verify the real moment against its timestamps), then run:
  python select_frames.py i-tried-making-a-painterly-shader-based-on-claude-monet <ts1> <ts2> ...
(seconds or mm:ss). This appends a "Captured Frames" section and updates the
frontmatter before you write the Structured Notes below.


### Intro [0:00]
**Transcript (timestamped):**
[0:00] This is a painterly shader I wrote based on the famous impressionist painter Claude Monet.
[0:04] It can be applied to images, video, and soon even games.
[0:07] But what makes Claude Monet's style so unique?
[0:10] And what does it take to mimic his style in a fragment shader?
[0:12] In this video, I'll walk you through my research and process in creating the shader,
[0:16] then we'll apply it to some subjects that Monet might have also chosen.


### Impressionism [0:20]
**Transcript (timestamped):**
[0:20] Claude Monet in the 1850s was already a talented young artist with some art training,
[0:24] with a supportive mother, and surrounded by fellow artists.
[0:27] What made him special though, was his unique vision of what painting could be.
[0:31] Much like how a graphics programmer can become obsessed with simulating light in a 3D world,
[0:35] Monet was obsessed with how natural light from a subject interacted with the viewer.
[0:39] His focus was on how he could accurately describe not what the brain says we see,
[0:43] but what the eye is literally seeing.
[0:45] This idea of capturing just the light of the subject was groundbreaking,
[0:49] and became a major pillar of impressionism.
[0:51] If we want to apply Monet's philosophy to a shader though, where do we even start?
[0:55] I have a few videos on the Voronoi algorithm in case you want a deeper explanation.


### Quick Recap of Voronoi [0:56]
**Transcript (timestamped):**
[0:59] The basic idea though, is that the algorithm lets us draw shapes in an organic looking grid,
[1:04] without any discontinuities.
[1:05] Because it's based on a grid, we can use the grid cell coordinates to sample the color in an image,
[1:10] and apply that color to the shape that we draw in the cell.
[1:13] That means we could do this, and very efficiently.
[1:16] So what sort of paint stroke shapes should we try to draw?


### Monet's Brush Work and Signed Distance Functions [1:17]
**Transcript (timestamped):**
[1:19] In this first painting, Houses of Parliament, if we look at the sky,
[1:22] we can see what I believe is an example of scumbling.
[1:25] That's when you put a bit of paint on a dry brush,
[1:27] and sort of scribble on the canvas loosely, over the previous coat of dry paint.
[1:32] Monet did this a lot with clouds, and to add atmosphere and texture to his work.
[1:36] Two other techniques we can see in this painting are long, aggressive strokes on the building,
[1:40] and short, Van Gogh-like strokes in the water.
[1:43] Let's just start with these.
[1:45] The paint strokes will be made using signed distance functions, or SDFs.
[1:49] In case you aren't familiar, SDFs are math functions,
[1:52] that describe shapes based on distances of all points in a coordinate space, to the center.
[1:57] To describe a paint stroke, I start with a box or rectangle SDF.
[2:00] I adjust the shape and gradient of the SDF using textures,
[2:03] and math functions like sine waves,
[2:05] until I get something that looks like an actual brush stroke.
[2:08] This is a UI I created in Shader Toy, with some variables to control the stroke shape.
[2:12] We have a dryness variable that determines how quickly the paint of a stroke will stop showing paint,
[2:16] which could be good for scumbling.
[2:18] We have noise to make things look more organic.
[2:20] A brush shape, which pushes the ends of the box out for variety,
[2:24] sine waves to get different arc shapes for water or clouds,
[2:27] and variables to control the width and height of the stroke.
[2:29] In other paintings by Monet, you can see when short strokes are taken to the extreme,
[2:33] you get a style known as pointillism.
[2:35] He is using that here in the trees, and we can recreate that now easily.
[2:38] In this last painting, Irises in Monet's Garden,
[2:41] there's a good example of how Monet uses in Pasto.
[2:44] In Pasto is where enough paint is used that it leaves visible raised areas of paint on the canvas.
[2:49] Monet used in Pasto to add texture and depth to specific elements of his work,
[2:53] like flowers, trees, or clouds.
[2:55] To get that, we need a bit more math.
[2:57] We can estimate the height gradient using the central difference method on the X and Y axis.
[3:01] The height in question will be the distance function's brightness.
[3:04] Then, I set up a 2D lighting model using the gradient as a normal map.
[3:08] The result is a realistic bump map and lighting effect.
[3:11] Now that we have Voronoi and stroke shapes,
[3:13] we can hard code a number of stroke types and see them all clearly when making adjustments.
[3:18] Some have more rounded ends, some have more curving, some have more in Pasto than others.
[3:23] We've created a paint stroke vocabulary.
[3:25] It would be sick if we could apply different strokes to different parts of the painting,
[3:29] depending on what object was being painted, but how on earth can we do that?


### HSV Segmentation [3:30]
**Transcript (timestamped):**
[3:33] Computer vision?
[3:34] Well, here is some advice from Monet himself.
[3:36] When you go out to paint, try to forget what objects you have before you.
[3:39] A tree, a house, a field, or whatever.
[3:41] Merely think, here is a little square of blue, here an oblong of pink, here a streak of yellow.
[3:46] If we take this advice too literally, we would write a shader that just duplicates the image pixel by pixel.
[3:52] To make a painterly shader, we need some sort of feature detection,
[3:55] but we the artist still need to do the observing and the painting.
[3:58] So how about we say, if the shader finds a feature like a color at a pixel,
[4:02] then we the artist will choose what sort of stroke technique to use there.
[4:06] And our choices will be based on our observations of your life and of Monet's style.
[4:11] Now, with just RGB, you can detect if a pixel is greenish
[4:14] and segment an image to get all the grass and then paint the grass.
[4:18] But what about colors that don't fit in red, green, or blue?
[4:21] Or what if we want to separate yellowish green from brownish green or vivid green from dull green?
[4:26] RGB isn't organized in a way that lets you easily isolate a range of color values.
[4:31] The best color space for this will have just the hue and a continuous spectrum like a rainbow.
[4:35] That way, we can check if a color's hue is within a range of hues.
[4:39] The HSV color space lets us do that and as well, it lets us do the same for saturation
[4:44] and for brightness or value.
[4:45] Here is a function that converts from RGB to HSV.
[4:48] And here is a user interface I cooked up in Shader Toy.
[4:52] The first six sliders let us threshold hue, saturation, and value.
[4:56] So we can check if a color is within some range in each of those values.
[4:59] I wrote a function that takes the threshold values from the UI and applies them to an image
[5:04] so that it only returns colors within the threshold.
[5:06] This way, I can play around and find important bounds.
[5:09] And I can hard code those proper bounds to detect each type of feature.
[5:12] If I do this based on the main elements of an image like grass, sky, etc.
[5:16] I can fully segment the image.


### Skin Detection [5:18]
**Transcript (timestamped):**
[5:18] It gets even cooler.
[5:19] Two commenters on my Van Gogh Shader suggested I find a way to detect faces so that I can
[5:23] paint them with more detail.
[5:25] The non-AI method of face detection I found is too slow for real time in a shader.
[5:29] What we can do though is detect skin.
[5:31] I found two papers that use HSV.
[5:34] The one I understood best simply adjusts the threshold to find skin colors.
[5:38] Humans have a wide variety of skin tones of course so we need to tweak this based on
[5:41] what skin tones we want.
[5:43] Also if there's anything else in the scene that is close enough in color, it will also
[5:47] be detected as skin.
[5:48] Those are two very small prices to pay though for free skin or face detection.
[5:52] So let's put everything together now.


### Recap of Shader So far [5:53]
**Transcript (timestamped):**
[5:54] The shader takes in an image, segments it based on the features we've defined, and
[5:57] for each cell in our Voronoi function we pass the segment ID along with other important
[6:02] information to the stroke function.
[6:03] The function has an if block that chooses the stroke parameters based on the segment
[6:07] ID and then draws the stroke.
[6:09] It also mixes the height of the stroke, this frame, with the last frame, and at the end
[6:13] of the shader we create the impasto effect.
[6:15] Here is the result of all this work but for a number of reasons, this first result actually
[6:19] looks quite bad.
[6:20] It was something to do with the lighting function and also the textures I used but I couldn't
[6:24] figure out exactly how to get it looking the way I wanted.
[6:27] I ended up stealing some code from my previous Van Gogh shader which made strokes that were
[6:31] cleaner.
[6:32] After a lot more tweaking, I ended up with this which we will apply to a bunch of things
[6:35] very soon.
[6:36] So far in this video, I've used some fundamental math concepts without explaining them in depth.


### Sponsor [6:37]
**Transcript (timestamped):**
[6:41] A number of you have mentioned enjoying my videos but not understanding the math.
[6:44] If you want to build a good foundation for projects like this, you should check out today's
[6:47] sponsor Brilliant.
[6:49] Brilliant is a learning platform based on the knowledge that we learn best by doing.
[6:52] They have thousands of interactive lessons on math, data analysis, AI, and programming.
[6:57] What I love about Brilliant is how it's set up to help me build a daily learning habit.
[7:01] While learning about feature detection and segmentation, I found and completed a short
[7:05] lesson about clustering on Brilliant.
[7:07] Then I got to see my score on the leaderboard go up and an email congratulating me.
[7:11] So I did another lesson.
[7:12] Having a system that keeps you learning daily will give you a massive advantage in the long
[7:16] term.
[7:17] What I want to share with you today is Brilliant's newly updated math courses.
[7:20] It will help you establish a strong foundation in algebra and build on that to master calculus
[7:24] and more.
[7:25] You will discover algebra that you already know but just don't realize yet.
[7:28] You will strengthen your logical reasoning and problem solving skills with lessons that
[7:32] aren't too hard but also not too easy.
[7:34] And lastly, the mathematical intuition and fluency you will gain from the visual nature
[7:38] of Brilliant's lessons will definitely help you in the next project you decide to start.
[7:42] Try everything Brilliant has to offer for free for a full 30 days.
[7:46] Visit brilliant.org slash use of 28 or scan the QR code on screen.
[7:51] Or you can click in the link in the description.
[7:52] You'll also get 20% off on an annual premium subscription when you sign up.
[7:57] Thank you Brilliant for sponsoring this video.


### Applying Shader to Monet's Subject Matter [7:58]
**Transcript (timestamped):**
[7:59] So we have a basic painterly shader.
[8:00] Let's take a minute to apply it to the sort of subjects Monet would use.
[8:04] He painted all outdoors which was called end plan air painting and focus on natural light.
[8:08] So let's choose some outdoor scenes with an emphasis on natural light.
[8:12] Monet's scenes often had trees, flowers, rivers, female models, cathedrals and trained.
[8:18] So I found some related images on Unsplash, segmented them and adjusted the brush strokes
[8:23] for each.
[8:24] Here is a daytime cathedral or castle scene.
[8:26] The impasto is way more pronounced on the actual building.
[8:29] I also have the grass rotated horizontally to match the smoothness of the grass and the
[8:34] image.
[8:35] The sky is nice and flat with a bit of impasto in the clouds as well.
[8:38] The sweet field scene is more basic with only four or five separate segments.
[8:42] I have the wheat strokes more vertical.
[8:44] The clouds have more impasto.
[8:45] One thing I forgot to mention is there are two layers of the effect.
[8:49] One layer for the low detail areas and one smaller one for the high detail areas.
[8:53] The areas are found using a hacky edge detection method with Mip mapping.
[8:57] The one I'm most proud of is this house scene which has the most detailed segmentation.
[9:02] The whole thing almost looks like a sort of embroidery.
[9:04] The impasto clouds have a metallic shine.
[9:06] The trees and grass has a natural movement.
[9:09] The water uses curved strokes and it contrasts the grass which is sitting upright.
[9:13] The whole scene feels alive like a windy day at the end of summer.
[9:17] I feel like you could predict which images would look best based on how many unique but
[9:21] meaningful segments you can make out of it.
[9:23] Here are a few with only four or so segments which with the reshade you would be able to
[9:26] do the segmentation part of this much faster and save presets.
[9:30] So you could have presets for different levels or areas of a game.
[9:34] Right now our shader is taking the color it sampled and applying it as paint to our canvas.


### Applying Monet's Color Theory and Final Result [9:37]
**Transcript (timestamped):**
[9:38] Monet observed though that often if we look closely we aren't seeing the colors we think
[9:42] we are but at some point along the way to us the light is mixing.
[9:46] So to recreate this effect he would paint unmixed complementary colors close to each
[9:50] other.
[9:51] Then when we look at the painting from a distance those colors will blend in a way that more
[9:54] closely mimics how natural light would work.
[9:56] To get a complementary color we can do a hue shift which means we convert to HSV and add
[10:01] or subtract 0.5 from the hue using Fract to wrap the result.
[10:05] That gives us a complement in terms of hue only.
[10:08] I wrote a conditional to randomly shift each stroke color either up or down.
[10:11] I noticed Monet's complements are much more subtle so I'm toning it down.
[10:15] Altogether we have this and the word that comes to my mind is dazzling or at least lively.
[10:19] Try squinting your eyes and comparing the image with the complementary colors and without.
[10:24] For me the one with complementary colors actually does seem more like what outdoor light would
[10:29] look like.
[10:30] It almost feels like it's capturing the limitations of the human eye which a camera doesn't.


### Discussion, How I would improve it, etc [10:37]
**Transcript (timestamped):**
[10:37] Now if I had more time I would have looked more into shadow detection because shadows
[10:41] were an important part of Monet's work.
[10:43] I also didn't have time to turn it into a reshade but with video of a game we can get
[10:47] an idea of what that might look like.
[10:49] Compared to the Van Gogh shader I previously made I would say this is more robust technically.
[10:53] I've solved the ghosting issue where moving things took too long to be redrawn.
[10:57] There is a large variety of strokes since we spent half the video on that and the segmentation
[11:01] also opens up a lot of possibilities for future projects.
[11:04] Overall I'd say this is closer to Monet's style than my Van Gogh shader was to the Van
[11:09] Gogh's style although both can be improved.
[11:11] A number of you left some really good comments on the Van Gogh video which is how this video
[11:15] happened so thank you for those.
[11:17] If you have more suggestions or feedback on this one I'd love to hear that too and hopefully
[11:20] use it in the next iteration.
[11:22] Thank you for watching and I'll see you in the next one.



---

## Structured Notes

### Core Technique
[PENDING EXTRACTION]

### Summary
[PENDING EXTRACTION]

### Key Steps
[PENDING EXTRACTION]

### UE Systems / Blueprints / Settings
[PENDING EXTRACTION]

### Difficulty
[PENDING EXTRACTION]

### UE Version
[PENDING EXTRACTION]

### Tags
[PENDING EXTRACTION]

---

## Related Entries
[PENDING EXTRACTION]
