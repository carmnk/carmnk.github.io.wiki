CDomShifter is an utility component shifting all children to a new parent in the DOM-tree. <br> 
This is in some cases necessary e.g. to shift components to another stacking context (modifying comonent's layer).   

_NOTE_
_remarkable in this component is the usage of React.Children.map (can't I use props.children.map?) AND _  
_especially the usage of React.cloneElement to create a clone with additional ref for the parent _

    

### Component Characteristics  
* React functional component 

### Dependencies 
* React, { useEffect } 

### Methods/Functions/Hooks 
* useEffect(() => {}, [])  ==> equ. to componentDidMount 

### Props
| Props       | Description    | Default     | Valid Input |
| :------------- | :----------: | -----------: | -----------: |
|  children | children as array   | ?, undefined, null?    | array of JSX elements <br> return([ ...]) |
|  idnewparent| string containing html id of new parent   | undefined    | string |
