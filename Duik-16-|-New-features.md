*The box is checked when the feature has already been implemented.
This list is not complete yet, it will be updated regularly with the ongoing development of Duik 16.*

# GENERAL

- [x] Settings in a file (can be synced with any provider like Dropbox)
- [x] Notes saved in a separate file (can be synced with any provider like Dropbox)
- [x] Brand new UI. Smaller, more beautiful. Work quickier.
- [ ] Auto-Updater for Duik (automatically donwnloads and installs Duik)
- [ ] Anchor points manager (move and align anchor points)
- [x] Layers created by Duik are now tagged with a marker. The marker can be renamed by the user, but cannot be removed: some data is stored internally to help Duik identify the layers and compute stuff.

# RIGGING

- [x] Structures, a whole new rigging process and improved user experience
- [ ] Re-written Autorig, even more versatile and easy to use

### Constraints
Constraint layers and properties to other layers and properties

- [x] *Position constraint*: the layer will translate with other layer(s)
- [x] *Orientation constraint*: the layer will rotate with other layer(s)
- [x] *Path constraint* (*CC2018* only): the layer will follow a bezier path (which can be animated itself)
- [x] *Parent link*: animate parent linking, with a percentage, link to as many layers as you wish, blend parent transformations
- [x] *Attachment*: Attach a layer to several other layers, with a precentage. Works a bit like sinning in 3D softwares (and parent linking, except the weights can be normalized but not animated, and the effect is quickier to compute)
- [x] *Bones*: Ability to create bones on puppet pins, but also any other spatial property, and on shapes too (*CC2018* only).
- [x] *Connector*: Connect almost any type of property, using the value or the velocity, to control any other properties. This new tool replaces the *Morpher* tool from older versions of Duik.
- [ ] Expression library. Easily save, edit and apply your expressions.

# AUTOMATIONS

- [x] *Randomize tool*: Randomize layer indices (move them in the stack)
- [x] *Paint rig*: Interpolation for diameter and color through the strokes.

### Effector

- [x] Control properties with a spatial effector

### Procedural animation

- [ ] Animate without keyframes, with easy parameters! The first one will be a walk cycle, followed by run cycles, and other animations.

# ANIMATION

- [x] Lots of UI improvements
- [x] *Keyframe selection tool* to easily batch select keyframes by type or by layers.
- [ ] *Copy/Paste animation*: Option to offset values when pasting.
- [ ] *Copy/Paste animation*: Mirror keyframes when pasting
- [ ] IK/FK snap and switch

### Kleaner (Keyframe cleaner)

*Smart tool to clean your keyframes (remove uneeded keyframes, fix interpolations...)*

- [x] Remove unneeded keyframes
- [x] Smooth animations with a smart interpolation algorithm which sets better auto-bezier interpolations
- [x] Spatial Interpolations: Auto-fix spatial interpolations.

### Animation & Rig library

- [ ] Easily save and load animations and rigs from and to multiple layers.

### Motion trails (*CC2018* only)

- [x] Easily display the trajectory of any layer in the composition, and add a trail following (or leading) it

### X-Sheet

- [x] New animation exposure controls.

### Animation blender

- [ ] Loop and blend several animations using events (markers)

# TOOLS

- [x] *Search and replace*: Ability to replace text in text layers too.

# I/O

- [ ] Import CSV from [Krita](https://krita.org) animation
- [ ] Export and import rigs in JSON
- [ ] Import storyboard and create animatic from [Wonder Unit Storyboarder](https://wonderunit.com/storyboarder/)