Here you will find the info you need to display a simple message on the screen in SGA. Make sure you have your [Required Setup](https://github.com/SKPG-Tech/PewPew-Live-SGA/wiki/Required-Setup) dealt with.
<br/>
<br/>
1. In your Level at the top define a local **SGA_Text_Parser** by pasting this line of code: <br/> 
`local SGA_Text_Parser = require("/dynamic/SGA_Text_parser.lua")` <br/> Make sure you change the path, to fit yours.
2. Use the lua function `SGA_Text_Parser.displaySGA(250fx, 250fx, 1fx, "SGA IN PEWPEW")` to show your given text at the entered location and in the specified scale as SGA Letters, it's that simple. The parser does all of the work for you.
<br/>
To fully understand the Parser, please take a look at the [documentation](https://github.com/SKPG-Tech/PewPew-Live-SGA/wiki/Documentation) !

