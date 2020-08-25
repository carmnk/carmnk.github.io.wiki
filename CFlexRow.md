CFlexRow is a Layout component representing a \<div> Flexbox containing n flex \<spans>, where n=amount of flex cols. 
<br> e.g.  
> `<div css={css`` display; flex> `<br>
> `<span>1st span</span> `<br> 
> `<span>2nd span</span> `<br> 
> `... `<br> 
> `<span>nth span</span> `<br> 
> `</div>`<br> 

### Component Characteristics  
* React class component 

### Dependencies 
* @emotion/core (simple css inline-styling)
* Context (experimental) 

### Methods/Functions/Hooks 
* render() 
* componentDidMount() - no functionality/experimental except of adding window.resize event listener 
* componentDidUpdate() - no functionality/experimental 
* onResize() - no functionality/experimental 

### Props
| Props       | Description    | Default     | Valid Input |
| :------------- | :----------: | -----------: | -----------: |
|  children<br> or ccontent <br> children has priority | children of span elements   | ?, undefined, null?    | any JSX element <br> wrapped in {[ and seperated by ,<br>\<CFlexRow>{["1", "2"]}\</CFlexRow |
| show | css restricted display toggle <br> -> if true=> display: flex; <br> -> else=> display: none; | true | bool | 
| flexbasis | css flex-basis of span elements | (1/n)*100% | n x css-length (px, em, %...) <br> wrapped in {[ and seperated by ,<br>\<CFlexRow flexbasis={["50%", "50%"]}> ...\</CFlexRow>|
| minwidth | css min-width of span elements | if flexbasis[i] abs in px=> minwidth[i]=flexbasis[i]<br>if flexbasis[i] is undefined or "auto => ""<br>if one flexbasis is abs (but not current)=>minwidth[i]="0%" <br> else => "350px" (FOCUS ON PARAGRAPHS)  | n x css-length (px, em, %...) <br> wrapped in {[ and seperated by ,<br>\<CFlexRow minwidth={["50%", "50%"]}> ...\</CFlexRow>|
| maxwidth | css max-width of span elements | if flexbasis[i] abs in px=> maxwidth[i]=flexbasis[i]<br>else => maxwidth[i]=""  | n x css-length (px, em, %...) <br> wrapped in {[ and seperated by ,<br>\<CFlexRow minwidth={["50%", "50%"]}> ...\</CFlexRow>|
| alignitems | css align-items of div element <br> vertically align items |  "stretch" | "stretch", "flex-start", "flex-end", "center" | 
| justifycontent| css justify-content of div element <br> horizontally align items |  "normal" | "normal", "flex-start", "flex-end", "center" ... |
| flexflow | css flex-flow of div element | "row wrap" | [row, row-reverse, column, column-reverse] <br> + [wrap, nowrap, wrap-reverse]
| flexgrow | css flex-grow of span elements | "1" | "0", "1" <br> could be modified for individual grow rates by using array
| flexshrink | css flex-shrink of span elements | "1" | "0", "1" <br> could be modified for individual shrink by when using array   
| height | css height of div element | "auto" | css-length (px, em, %...) | 
| heightmobile | css height media-querry<!600px! | height (see above)  | css-length (px, em, %...) |  
| margin| css margin of div element |"0px" | css-length (px, em, %...) |
| padding| css padding of div element |"0px" | css-length (px, em, %...) |