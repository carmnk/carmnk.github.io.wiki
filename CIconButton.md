CIconButton is an (user) input button component using Material UI's IconButton and Tooltip. It's basically composed like that.  

`<Tooltip> `<br>
`<IconButton> `<br>
`{children} `<br>
`</IconButton> `<br>
`</Tooltip> ` <br>

* If DoDisplayTooltip=false => the wrapping \<Tooltip> component is not returned 
* children can be any jsx component, instead of using children you can alternatively use the icon prop  

### Component Characteristics  
* React functional component 

### Methods/Functions/Hooks 
* MUIIconBtnclass(p_background, p_backgroundhover) - customizes Material UI's IconButon 
* MUITooltipclass(p_background, p_color) - customizes Material UI's Tooltip


### Dependencies 
* @material-ui/core/IconButton
* @material-ui/core/styles
* @material-ui/core/Tooltip

### Props
| Props       | Description    | Default     | Valid Input |
| :------------- | :----------: | -----------: | -----------: |
|  children<br>icon | component's children <br> usually an icon component   | ?, undefined, null?    | any JSX element |
|  background | css background of IconButton | "transparent"    | css color |
|  backgroundhover | css background of hovered IconButton | "#99999999"    | css color |
| OnClick | js-function for onClick event | null | js-function | 
|  label | aria-label and tooltip label | "IOU a label"    | string |
|  ttip_background| css background of tooltip| "#666"    | css color |
|  ttip_color| css color of tooltip| "white"    | css color |
|  DoDisplayTooltip| bool determining if Tooltip is displayed | true    | bool |
|  DoDisplayTTArrow| bool determining if Tooltip has an arrow<br> if DoDisplayTooltip=true | true    | bool |
|  tooltipplacement| string determining position of tooltip | "bottom"    | restricted keywords: <br>'bottom-end', 'bottom-start', 'bottom'<br>'left-end', 'left-start', 'left' <br> 'right-end', 'right-start', 'right' <br> 'top-end', 'top-start', 'top' |