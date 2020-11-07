component based on CTextFieldValueChecked with a little customization for file urls: 

### CTextFieldUrlChecked: 
####  Dependencies
- React
- TextFieldValueChecked

#### Props 
- fileExtension: considered in isUrl validity check function 

#### function 
- isUrl(val_str): checks if provided url starts with "https://", if there is a dot and slash after that and if last 4 chars are "."+FileExtension 
-> very simple urlcheck which should be replaced by better method. (what if fileextension has less or more than 3 chars), position of dot and slash is not relevant in current check just their presence. 

#### limitations/TODO 
- see above isUrl function 
- isError from CTextFieldValueChecked is not considered anymore but overwritten 

