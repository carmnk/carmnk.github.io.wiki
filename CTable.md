### CTable
CTextFieldFile is a MUI-Table component wrapper making component usage easier and adding some functionality. 

####  Dependencies
   * React 
   * MUI: Table, TableBody, TableCell, TableContainer, TableHead, TableRow, TableSortLabel, Toolbar, Typography, Paper, Checkbox, makeStyles, (TablePagination)
   * PropTypes 
   * clsx 
####  Props
   * header[{}] : (opt, default=[] -> if header prop is not provided useHeader-prop is set to false) <br> = Array of objects containing header values and settings with following object propertys supported:  
     * id (required): string id used in table for object keys, Header TableCell keys 
     * label: (opt, string, default "") header label 
     * numeric (opt, default not true=>false): boolean indicating if column's data is numeric. numeric data (=true) is aligned right, other data is aligned left
     * disablePadding (opt, default not true=>false): boolean - currently just adjusting padding <u>in header!!!!</u> CHECK !!! if true MUI's TableCell padding prop is "none", if false it's "default". 
   * data[{}] : (opt, default=[]) <br> = Array of objects containing header values and settings with following object propertys supported:  


   * ...other - all other MUI Textfield props are forwarded to MUI's base <TextField> Component. Props which are not compatible with value-prop controlled Textfields do not comply with TextFieldFile, too. 
####  State 
  * 

#### Refs 
  * 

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