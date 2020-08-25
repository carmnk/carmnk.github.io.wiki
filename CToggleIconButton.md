CToggleIconButton is an (user) input button component using Material UI's IconButton and Tooltip. <br><br> 
It's an extension (actually composition) of CIconButton enabling it to toggle two icons using a state var called ToggleState (can be 0 or 1). <br>
In order to access ToggleState it's used as parameter for the OnClick (prop) EventHandler. 
<br>e.g.  <br>
`<CToggleIconButton OnClick={(toggled) => {console.log(toggled) }} >...</CToggleIconButton> `<br>
`==> (new) ToggleState=0 => console: 0`<br>
`==> (new) ToggleState=1 => console: 1`
  

The component is basically composed like that.  

`<Tooltip> `<br>
`<IconButton> `<br>
`{children} ` where children[0] and children[1] are toggled<br>
`</IconButton> `<br>
`</Tooltip> ` <br>

* If DoDisplayTooltip=false => the wrapping \<Tooltip> component is not returned 
* children must be an array of 2 jsx components. Instead of using children you can alternatively use the icon<u>s</u> prop  

### Component Characteristics  
* React functional component 

### Methods/Functions/Hooks 
* MUIIconBtnclass(p_background, p_backgroundhover) - customizes Material UI's IconButon 
* MUITooltipclass(p_background, p_color) - customizes Material UI's Tooltip
* Toggle()
* jsxOnClick() - wrapping Toggle() and the external OnClick (Hook?)


### Dependencies 
* @material-ui/core/IconButton
* @material-ui/core/styles
* @material-ui/core/Tooltip
* [CIconButton](<CIconButton>)

### Props
| Props       | Description    | Default     | Valid Input |
| :------------- | :----------: | -----------: | -----------: |
|  children<br>icon<u>s</u> | component's children <br> usually an icon component   | ?, undefined, null?    | any JSX element |
|  background | css background of IconButton | "transparent"    | css color |
|  backgroundhover | css background of hovered IconButton | "#99999999"    | css color |
| OnClick | js-function for onClick event | null | js-function | 
|  label | aria-label and tooltip label | "IOU a label"    | string |
|  DoDisplayTooltip| bool determining if Tooltip is displayed | true    | bool |
|  DoDisplayTTArrow| bool determining if Tooltip has an arrow<br> if DoDisplayTooltip=true | true    | bool |
|  tooltipplacement| string determining position of tooltip | "bottom"    | restricted keywords: <br>'bottom-end', 'bottom-start', 'bottom'<br>'left-end', 'left-start', 'left' <br> 'right-end', 'right-start', 'right' <br> 'top-end', 'top-start', 'top' |
|  ttip_background| css background of tooltip| "#666"    | css color |
|  ttip_color| css color of tooltip| "white"    | css color |