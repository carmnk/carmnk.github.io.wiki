### CTextFieldFile: 
CTextFieldFile is a Textfield which is coupled to an visually hidden <input type="file"/> html element to get advantage of it's open file dialog. 

####  Dependencies
   * React from react
   * TextFieldValueChecked ... 
   * import { useCombinedRefs } from "./utils";
####  Props
   * value: disabled, will be controlled internally (coupled to hidden html input element)
   * onChange: disabled since CTextFieldFile is controlled by MUI's value prop. (no manual user input accepted) 
   * usePasteBtn: disabled, paste files from clipboard is currently not supported 
   * isError: disabled, currently just checked if file is provided, TODO - isError prop should be considered (override or additional to current check) 
   * onDeleteInput: disabled since CTextFieldFile is internally controlled by MUI's value prop. (no manual user input accepted) 
   * InputProps: will be forwarded to underlying TextFieldValueChecked but InputProps.readonly=true is overridden (see also TextFieldValueChecked)
   * inputProps: will be forwarded to underlying TextFieldValueChecked but inputProps.onClick is overridden
***
   * onEnter = (file as blob) => doSomething(), function with provided file (blob object) as parameter which is triggered when user provides file by clicking on Input or IconButton  
   * inputAccept = "accept" parameter for html <input type="file" accept={inputAcceot}/> element 
   * placeholder - default: "Click to select file", can be overwritten by providing this prop
   * ref - ref of Textfield is forwarded 
   * inputFileRef - ref of hidden <input type="file"/> is forwarded 
   * ...other - all other MUI Textfield props are forwarded to MUI's base <TextField> Component. Props which are not compatible with value-prop controlled Textfields do not comply with TextFieldFile, too. 
####  State 
  * [InputFile, setInputFile]

#### Refs 
  * InputRefInner - Dom Ref to Input usable internally inside component 
  * InputRefCombined - Dom Ref to Input passed to  inputRef prop

#### Effects: 
- none 

#### Customization 
- Component can be customized by using a MUI ThemeProvider - palette.primary.main and palette.error.main are used for underline (default, resp. MUI prop variant: normal/filled) resp bordercolor (MUI prop variant: outlined) 
- one-time situation customization is currently not yet supported (not yet implemented or is it? props are forwarded, should actually work!?)

#### Limitations/ TODO
- MUI's error is not supported but replaced by IsError prop 
- InputProps.endAdornment  provided by prop is not considered because it's overwritten with preset Iconbuttons  (currently even if all Bottons are disabled (useDelBtn , usePasteBtn , useEnterBtn) = false
- IconButtons are currently not customizable (icon, color, size)
- see above... 