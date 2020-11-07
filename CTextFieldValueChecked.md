CTextFieldValueChecked: 
* Dependencies
   * React, useRef, useState from react
   * MUI: TextField, IconButton, InputAdornment
   * MDI: Icon, mdiDelete, mdiSubdirectoryArrowLeft
   * Utils: useCombinedRefs
*Props
   * isError:  
     a) boolean  - if true TextField is in error state (just like MUI's Textfield error prop) <br>
     b) function  = (val) => {return someboolvar}, function with Textfield's value as parameter that returns individual error state 
   * onChange: just like MUI's onChange prop but added error check function before your props function is exec. 
   * onEnter = (val) => doSomething(), function with Textfield's value as parameter that will be executed when user presses enter (device or Icon) 
   * defaultValue - just like MUI's defaultValue but added error check function 
   * inputRef - MUI's inputRef to the input html element. will be used but forwarded just like MUI does.
   * inputProps -  MUI's inputProps but added endAdornment (see props below) 
     a) useDelBtn - determines if delete IconButton shall be added inside input (on the right)  
     b) usePasteBtn - determines if paste Iconbutton shall be added inside input (on the right) 
     c) useEnterBtn - determines if enter Iconbutton shall be added inside input (on the right)
   * ...other - all other MUI Textfield props are supported and forwarded to MUI's base <TextField> Component 

