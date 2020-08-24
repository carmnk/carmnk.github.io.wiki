CBlock is a simple Layout component representing (resp. wrapping) a single, customizable \<div> block element  

### Component Characteristics  
* React class component 

### Methods/Functions/Hooks 
* render() 

### Dependencies 
* @emotion/core (simple css inline-styling)

### Props
| Props       | Description    | Default     | Valid Input |
| :------------- | :----------: | -----------: | -----------: |
|  children | children of div block   | ?, undefined, null?    | any JSX element |
| id   | html div id (\<div id={id}>) | ""  | string (must be unique in html doc) | 
| show | css restricted display toggle <br> -> if true=> display: block; <br> -> else=> display: none; | true | bool |  
| position | css position | "static"  | static, relative, absolute, fixed, sticky | 
| width | css width | "100%"  | css-length (px, em, %...) | 
| height| css height| "auto"  | css-length (px, em, %...) | 
| heightmobile | css height media-querry<!600px! | height (see above)  | css-length (px, em, %...) | 
| top| css top, no effect if position=static| "auto"  | css-length (px, em, %...) | 
| bottom| css bottom, no effect if position=static| "auto"  | css-length (px, em, %...) |
| left| css left, no effect if position=static| "auto"  | css-length (px, em, %...) |  
| zindex | css z-index | "auto" | "auto" or +-int |
| background | css background, no semicolon at end required |"transparent" | css-color | 
| color | css color (text), no semicolon at end required |"black" | css-color |
| margin| css margin, no semicolon at end required |"0px" | css-length (px, em, %...) |
| padding| css padding, no semicolon at end required |"0px" | css-length (px, em, %...) |
| textalign| css text-align, no semicolon at end required |"left" | (left, right, center, justify, justify-all) |
| border| css border, no semicolon at end required |"0px solid black" | 
| borderradius| css border-radius, no semicolon at end required |"0px" |  
| boxshadow| css box-shadow | "0" | 4x css-length + 1x color <br> (e.g. "0px 2px 4px -1px rgba(0,0,0,0.2)")
| addCSS | prop to add custom css features | "" | string <br> containing any css-style <br> closed by semicolon    