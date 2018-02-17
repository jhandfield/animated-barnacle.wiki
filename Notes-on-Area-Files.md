# About
This page catalogues changes that had to be made to the stock Rom2.4b6 area files to load correctly in ROMSharp, typically because the original files contain bugs/incorrect syntax.

# midgaard.are
* Mobile #3022, the guildmaster:
  * The mob's long description is missing its description terminator; I've added line #240, "~"
  * The mob has contains two race definitions on (new) lines 241 (human) and 242 (unique). Other guildmasters (in this area, and others) only have a single race, so I believe this to be a legitimate error in the original file. As such, I've removed line 241, the unique race definition.