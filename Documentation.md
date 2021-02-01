## Here you can find all of the Documentation of the **SGA_Text_Parser**.

string function `SGA_Text_Parser.displaySGA(x, y, scale, Text)`<br/>
The function that displays the given Text as SGA letters.
Takes in 4 values:<br/>
x, y - position (fx, fx)<br/>
scale - the scale of the text (fx)<br/>
Text - the text you want to be displayed in SGA. Notice: The messages Letters **MUST** be in Upper case (string)<br/>
Returns debug info as a string, to be used later as a print command<br/>
Code Examples:<br/>
`SGA_Text_Parser.displaySGA(250fx, 250fx, 1fx, "SGA IN PEWPEW")`<br/>
`pewpew.print(SGA_Text_Parser.displaySGA(250fx, 250fx, 1fx, "SGA IN PEWPEW"))`

***

string function `SGA_Text_Parser.disposeLetters(animationBool, animationTime)`<br/>
The function that disposes the shown SGA letters.
Takes in 2 values:<br/>
animationBool - should the dispose include an animation, (Has a default of false) (bool)<br/>
animationTime - the animation time, (Has a default of 30) (int)<br/>
Returns debug info as a string, to be used later as a print command<br/>
Code Examples:<br/>
`SGA_Text_Parser.disposeLetters()`<br/>
`pewpew.print(SGA_Text_Parser.disposeLetters(true, 120))`