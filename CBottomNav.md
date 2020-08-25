CBottomNav is a high-level navigation component using Material UI's BottomNavigation, BottomNavigationAction and ThemeProvider which are wrapped in a [CBlock](<CBlock>)

## **<u>TODO: CBottomNav's onClick Functions !!! </u>**

### Component Characteristics  
* React functional component 

### Dependencies 
* @material-ui/core/styles
* @material-ui/styles
* @material-ui/core/BottomNavigation
* @material-ui/core/BottomNavigationAction
* [CBlock](<CBlock>)
* [CMIcon](<CMIcon>)

### Methods/Functions/Hooks 
* MUITheme(color)
* MUIStyle_bottomnav()

### Props
| Props       | Description    | Default     | Valid Input |
| :------------- | :----------: | -----------: | -----------: |
|  children | not supported! | null?    | - |
|  labels | array of Labels   | ["IOU some label"]    | array of string <br>  {["...", "...", "..."]} |
|  icons| array of jsx-elements   | [\<CMIcon />]    | array of jsx elements <br> {[..., ...., ...]}  |
|  DoDisplay | bool dertermining if CBottomNav is displayed | true | bool | 
| position | css position of CBlock wrapper | "fixed" | css position | 
| layoutposition | keywords dertermining if BottomNav is positioned at top or bottom | "bottom" | keywords: <br> "top", "bottom" | 
| width | css width | "100%"  | css-length (px, em, %...) | 
| height| css height| "auto" <br> <u>recommended to set height<br>otherwise jiggles on animation</u>   | css-length (px, em, %...) | 
| background | css background |"white" | css-color | 
| backgroundselected | css background for selected item |background <br> see above | css-color | 
| color| css color (Text) |"#000" | css-color | 
| colorselected | css color for selected item |color <br> see above | css-color | 
| iconcolor| css icon color<br> injects css "color" attribute in icons if iconcolor !=undefined  | undefined | css-color | 
| iconcolorselected| css icon color for selected item <br> injects css "color" if iconcolorselected!=undefined |undefined | css-color | 