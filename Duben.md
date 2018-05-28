# Duben - Duduf Benchmark: compare performances of After Effects.

> With recent projects we worked on at [Rainbox](https://rainboxprod.coop), we had a lot of performance issues with After Effects, as the projects we've built were very heavy, both for animation with complex character rigs, and for compositing with lots of effects, and an extensive use of expressions, big resolutions, and theater quality...
> We've made a lot of research to be sure to improve the performance the best we could, with questions like "what version of After Effects is the best for animation, and for rendering?", "is it better to draw a solid with masks, or shape layers?"...

> In order to answer those questions, we've run some tests, and built some tools. Duben is one of them.

Duben is a simple tool to benchmark the performance of an installation of After Effects against other versions and hardware.
Duben has been tested with all versions of After Effects since CS6. Under CS6, it might work too, but the UI results won't be accurate due to script limitations on those older versions.

It measures:

- [x] The performance of the [expressions](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-Expressions) evaluation
- [x] The the performance when drawing [shapes](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-Shapes)
- [x] The performance when computing [effects](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-Effects)
- [x] The performance of the [script](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-Script) evaluation and running  
- [x] The performance of the [user interface](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-ui) of After Effects

Not implemented yet, but could be useful:

- [ ] 3D Performance  
- [ ] The performance when rendering specific file formats, especially EXR and PNG

## Results

Running a lot of times the script on different versions of After Effects, and different hardwares, will help us know what is the best version we can use and how the hardware influences the performance of After Effects. These results can help choose a new hardware or which version of After Effects will be the best for a specific project.

We will be compiling all the results you send us, and post the details in an *.ods format (open document spreadsheet) here.

> ***Important Notice***: Although having a look at the results of the community may help you in your decision for buying new hardware or choosing which version of After Effects to use, these results may vary on your own system, they are not to be taken as an absolute reality. Also, this script do not test each and every little thing After Effects can do, your experience with the software has to be taken into account too! The most important thing you have to know is that *the latest version of a software is not necessarily the best for you*, and the "best" hardware sometimes makes only very little difference, if not no difference at all. Choose carefully, and the choice is personnal.

Here's an abstract of the results we've got so far:

### Versions of After Effects:

Main scores:

* **Best Total Score**:  
* **Best Renderer Score**:  
* **Best UX/UI Score**:     

Details:

* Best Expressions score:   
* Best Effects score:
* Best Shapes score: 
* Best Scripts score: 
* Best UI Score: 

### Hardware notes:



## Documentation

1. [How Duben works, how to use it](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-How-to).
2. [Expressions](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-Expressions).
3. [Shapes](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-Shapes).
4. [Effects](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-Effects).
5. [Script](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-Script).
6. [User Interface](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-UI).
7. [Total](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben-Total).