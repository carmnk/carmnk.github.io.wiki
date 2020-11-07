### CTextFieldValueChecked: 
####  Dependencies
   * React, useRef, useState, useEffect from react
   * MUI: TextField, IconButton, InputAdornment
   * MDI: Icon, mdiDelete, mdiSubdirectoryArrowLeft, mdiContentPaste
   * clipboardy: import * as clipboardy from clipboardy; 
   * Utils: useCombinedRefs
####  Props
   * isError (will provoke rerender if prop is changed):
     a) boolean  - if true TextField is in error state (just like MUI's Textfield error prop) <br>
     b) function  = (val) => {return someboolvar}, function with Textfield's value as parameter that returns individual error state 
   * onChange: just like MUI's onChange prop but added error check function before your props function is exec. 
   * onEnter = (val) => doSomething(), function with Textfield's value as parameter that will be executed when user presses enter (device or Icon) 
   * onDeleteInput ("") => doSomething(), function (passing emptied Textfield), required for value-controlled Textfields (see MUI, if value is set user interaction will not modify textfield without additional code)
   * defaultValue - just like MUI's defaultValue but added error check function 
   * inputRef - MUI's inputRef to the input html element. will be used but forwarded just like MUI does.
   * InputProps -  MUI's inputProps but added endAdornment (see props below) -> currently InputProps.endAdornment  provided by prop is not considered because it's overwritten with preset Iconbuttons 
     a) useDelBtn - determines if delete IconButton shall be added inside input (on the right)  
     b) usePasteBtn - determines if paste Iconbutton shall be added inside input (on the right) 
     c) useEnterBtn - determines if enter Iconbutton shall be added inside input (on the right)
   * ...other - all other MUI Textfield props are supported and forwarded to MUI's base <TextField> Component 
####  State 
  * [IsValError, setIsValError]

#### Refs 
  * InputRefInner - Dom Ref to Input usable internally inside component 
  * InputRefCombined - Dom Ref to Input passed to  inputRef prop
  * InputValueRef - Cached value of Input (either value prop or user input) - no rerendering but caching for events 

#### Effects: 
  * [] - corresponds to ComponentDidMount (inital error echeck, InputValueRef  assignment and adding Eventlistener for keyup event) 
  * return() => {} ...[] - corresponds to ComponentWillUnmount (removing EventListener for keyup event)
  * [props.value] (error check and update of InputValueRef)
  * [props.isError] (error check -> is always triggered when isError is function?)

#### Customization 
- Component can be customized by using a MUI ThemeProvider - palette.primary.main and palette.error.main are used for underline (default, resp. MUI prop variant: normal/filled) resp bordercolor (MUI prop variant: outlined) 
- one-time situation customization is currently not yet supported (not yet implemented or is it? props are forwarded, should actually work!?)

#### Limitations/ TODO
- Paste by click on Paste-IconButton requires user consent 
- MUI's error is not supported but replaced by IsError prop 
- InputProps.endAdornment  provided by prop is not considered because it's overwritten with preset Iconbuttons  (currently even if all Bottons are disabled (useDelBtn , usePasteBtn , useEnterBtn) = false
- IconButtons are currently not customizable (icon, color, size)