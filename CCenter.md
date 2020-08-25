CCenter is a simple Layout component representing (resp. wrapping) a single, customizable, centered \<div> block element  

### Component Characteristics  
* React class component 

### Dependencies 
* @emotion/core (simple css inline-styling)

### Methods/Functions/Hooks 
* render() 

### Props
| Props       | Description    | Default     | Valid Input |
| :------------- | :----------: | -----------: | -----------: |
|  children | children of div block   | ?, undefined, null?    | any JSX element |
| width | css width of div | "75%" | css-length (px, em, %...) | 
| widthmobile | css width of div (media-queried @ <=600px) | "98%" | css-length (px, em, %...) | 
| widthtablet | css width of div (media-queried @ 601-960px) | "90%" | css-length (px, em, %...) | 
| DoOnlyCenter | if true css width:max-content <br>and width/widthmobile/widthtablet is disabled | false | bool | 
| margin-top | css margin-top of div <br>(margin-left and margin-right=auto to center) | "0px" | css-length (px, em, %...) | 
| margin-bottom | css margin-bottom of div <br>(margin-left and margin-right=auto to center) | "0px" | css-length (px, em, %...) | 
| padding | css padding of div  | "0px" | css-length (px, em, %...) | 
| addCSS | prop to add custom css features | "" | string <br> containing any css-style <br> closed by semicolon  