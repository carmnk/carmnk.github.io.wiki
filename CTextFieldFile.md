### CTextFieldFile: 
####  Dependencies
   * React from react
   * MUI: TextField
####  Props
   * onChange: just like MUI's onChange prop but added error check function before your props function is exec. 
   * onEnter = (val) => doSomething(), function with Textfield's value as parameter that will be executed when user presses enter (device or Icon) 
 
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