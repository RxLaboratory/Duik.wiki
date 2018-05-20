[Duben](https://github.com/Rainbox-dev/DuAEF_Duik/wiki/Duben) > Expressions

To test expressions, Duben will create a composition with a layer which contains an expression written specifically to test the performance of its evaluation. **It then renders the last frame of the composition and measures how long it takes**.

This is the expression used:

    var result = [2,2];
    //not optimized loop
    for (var i = 0;  i < time/thisComp.frameDuration; i++)
    {
    //failing try catch
    try { fail } catch (e)
    {
    //compute using previous frame value on other layer
    result += thisComp.layer("Layer1").position.valueAtTime(i*thisComp.frameDuration);
    }
    }
    result;

To measure only the evaluation of the expression, the composition is only 4 pixels wide, and the layer is a simple solid 4 pixels wide too.