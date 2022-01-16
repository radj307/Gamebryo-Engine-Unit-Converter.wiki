# Bethesda Engine Unit Converter Wiki

## Why this exists
While making [Another Archery Tweak](https://www.nexusmods.com/skyrimspecialedition/mods/41018) I noticed the lack of any utilities to convert between real-life units & the game engine's "Units", and decided to do something about it.  

After a lot of searching due to Bethesda's questionable choice of calling their length measurement units "Units", I stumbled upon [this helpful table](https://www.creationkit.com/index.php?title=Unit) on the creation kit wiki.  

## Detailed Usage Guide for Less-Experienced Terminal Users
To understand what is and isn't allowed on the commandline, you need to know how the program handles arguments.  
Most of this information is transferable to any other CLI program, with some exceptions, such as terminology.  

### Terminology

- #### _Argument_  
  Strings of characters that appear after the executable name and are passed directly to the program.  
  They are separated with spaces, and either single or double quotation marks can be used to pass multiple words as one argument.  
  An argument may have one of 3 types, denoted by the number of prefix dashes.   

- #### _Parameter_
  Any __Argument__ that does __not__ have any dashes as a prefix.  
  
- #### _Option_  
  This is a type of __Argument__ that has a special meaning to the program, and is usually used to specify optional features or modes.  
  Certain specific options may capture additional input in the form of the following __Parameter__, or by appending an equals sign.  
  Example: `ckconv --precision=8`, and `ckconv --precision 8` mean the same thing.  
  _Note: Appending input with `=…` does not work if the input contains a space, use `="…"` instead._

- #### _Long-Form Option_
  These are multiple-character __Options__ that use 2 dashes as a prefix.   
  Example: `ckconv --no-color`

- #### _Short-Form Option_, or _Flag_
  These are single-character __Options__ that use 1 dash as a prefix, and are usually used as an alias for a long-form option.    
  Flags are unique in that they can be chained together using a single dash.    
  Only the flag at the end of the chain may capture additional input.    
  Example: `ckconv -nq` is the same as `ckconv --no-color --quiet`

### 
