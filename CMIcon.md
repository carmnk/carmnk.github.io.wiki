CMIcon is a simple data display component returning an material design font icon \<i class="material-icons">face</i> 
<br> sourced from https://fonts.googleapis.com

### Component Characteristics  
* React functional component 

### Methods/Functions/Hooks 
* none

### Dependencies 
* \<head>..\<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet"/>...\</head> <br> which is done in html.js when using the project as starter 


### Props
| Props       | Description    | Default     | Valid Input |
| :------------- | :----------: | -----------: | -----------: |
|  iconname | iconname acc. to <br>https://material.io/resources/icons/   | "error"    | string <br> see https://material.io/resources/icons/ |
|  iconsize | icon font size   | "24px"    | css-length (px, em, %...)  |
|  color | icon color   | "black"    | css color  |
|  background| icon background color   | "transparent"    | css color  |