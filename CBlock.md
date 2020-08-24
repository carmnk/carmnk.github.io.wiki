# CBlock 
CBlock is a simple Layout component representing (resp. wrapping) a customizable \<div> block element  

### Dependencies 
* @emotion/core (simple css inline-styling)

### Props
| Props       | Description    | Default     | Valid Input |
| :------------- | :----------: | -----------: | -----------: |
|  children | children of div block   | ?, undefined, null?    | any JSX element |
| id   | html div id (\<div id={id}>) | ""  | string (must be unique in html doc) | 
| background | css background, no semicolon at end required |"transparent" | css-color | 
| color | css color (text), no semicolon at end required |"black" | css-color |
| margin| css margin, no semicolon at end required |"0px" | css-length (px, em, %...) |
| padding| css padding, no semicolon at end required |"0px" | css-length (px, em, %...) |
| border| css border, no semicolon at end required |"0px solid black" | 
| borderradius| css border-radius, no semicolon at end required |"0px" |
| textalign| css text-align, no semicolon at end required |"left" | (left, right, center, justify, justify-all) |  