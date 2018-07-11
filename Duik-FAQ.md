If you don't find the answer to your question here, come and ask for help on [the official forum](https://forum.rainboxprod.coop)!

# General

### Can I use Duik Bassel on After Effects XX? (replace XX by any version name)

Duik Bassel has been tested and works on all versions since CS6. That means CS6, CC, CC2014, CC2015, CC2017 and CC2018 support Duik.

We do not test Duik on versions older than CS6, so it may or may not work properly, we don't know ;) But you can test it yourself, it won't break anything!

> Although Duik works well on older versions of After effects, some features may be deactivated, like some tools working with Bézier paths only on CC2018 and newer.

If you need older versions of Duik which work with earlier versions of After Effects, you can get them there: https://github.com/Rainbox-dev/DuAEF_Duik/tree/master/Release/Duik

The 10th version even works with After Effects 7.0!

### Can I keep (or safely remove) the older versions of Duik (15)?

Duik Bassel can be installed along with Duik 15 or any other older version, it will not replace them, and you can continue to use both without any issue.

However, if you don't need Duik 15 anymore, you can safely remove it: just delete all files with "duik" in their names in the `ScriptUI Panels` folder of After Effects, _except_ `Duik Bassel.jsx` which is the only one needed by Duik Bassel.

### What is this ffmpeg file provided with Duik Bassel?

[ffmpeg](http://ffmpeg.org/) is another free software for decoding, encoding and transcoding media files. It is needed by Duik Bassel for some specific features, especially the [*Export to Audition*](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Audition) function which is able to transcode audio files, thanks to ffmpeg.

# Rigging

### How can I scale a rigged character in Duik Bassel?

It is not possible to scale the rig itself yet without adjusting some expressions, **but**:

- We're still working on this, and still have hope that in a future version of Duik you'll just have to scale the controllers.

- With the new "Extract Controllers" feature, you can already scale a rigged character:
  1. Add the rigged comp into another comp.
  2. Select the precomposition layer and, in the controllers panel of Duik, click on "Extract controllers"  
You can then animate from outside of the precomp, with the extracted controllers, AND you can scale the precomposition layer to scale the rig (the controllers will follow).  
WeI think this is a good workaround, you just have to take care of the resolution as it's a precompositon (and rasterization may not work properly with the rig), scaling up will damage it a bit, but scaling it down is ok.