### CTable
CTable is a MUI-Table component wrapper making component usage easier and adding some functionality. 

`<div TableContainer>`<br>
`  <div Toolbar>`<br>
`</div TableContainer>`

####  Dependencies
   * React 
   * MUI: Table, TableBody, TableCell, TableContainer, TableHead, TableRow, TableSortLabel, Toolbar, Typography, Paper, Checkbox, makeStyles, (TablePagination)
   * PropTypes 
####  Props
   * header[{}] : (opt, default=[] -> if header prop is not provided useHeader-prop is set to false) <br> = Array of objects containing header values and settings with following object propertys supported:  
     * id (required): string id used in table for sorting functionality. Must correspond to data-prop  --> TODO auto assign internal ids ???
     * label: (opt, string, default "") header label 
     * numeric (opt, default not true=>false): boolean indicating if column's data is numeric. numeric data (=true) is aligned right, other data is aligned left
     * disablePadding (opt, default not true=>false): boolean - currently just adjusting padding <u>in header!!!!</u> CHECK !!! if true MUI's TableCell padding prop is "none", if false it's "default". 
   * data[{}] : (opt, default=[]) <br> = Array of objects containing table data values. 
      * *header-id*: SomeCellContent in col of *header-id*. In general any valid js object key can be used for object-prop-keys. If sorting functionality is required data's *header-id* must correspond to header id's. 
      * e.g. data could look like this: data=[{name: "John Doe", age: 33, ...}, {name: "Jane Doe", age: 33, ...}...]
* title: (string, opt default="Title") Title shown in Toolbar if useToolbar !== false 
* preview: (int, opt default=0) if preview>0 only first n=preview items are displayed in table. Array is unchanged.  
* useToolbar: (bool, opt default=true) - determines if toolbar and title shall be displayed 
* useHeader: (bool, opt default=true) - determines if header (<th> elements) shall be displayed
* useSelectableRows: (bool, opt default: true) - determines if rows shall be selectable and if first column shall be filled with checkboxes to select. 
* useSelectableAllRows (bool, opt default: true) - determines if in header appears a checkbox to select all items (if useHeader and useSelectableRows)
* doColorHeader: (bool, opt default: true) - determines if header row has background color. By default it's MUI's theme.palette.primary.main. When stickyheader===true -> header will still have a default background color "#fafafa". 
* doColorRows(bool, opt default: true) - determines if rows have background color and hover color effect. By default even rows are colored with MUI's theme.palette.primary.light and all rows are displayed with background color (background: theme.palette.secondary.main) when hovered. 
* stickyHeader: header will be sticky if (useHeader) acc. to MUI's Table stickyHeader prop. 
* TableContainerProps: MUI's TableContainer props. Can be easily customized by using TableContainerProps={{style: {border: "1px solid #333", maxHeight: "400px", }, className  }}
* headerRowStyle: (opt, default undefined): if defined and typeof object -> styles defined in this object are applied to header row (actually all cells indivually). 
* size: (opt, default "small") MUI's Table size property 
* ToolbarProps props for MUI's toolbar, if not set a class is assigned to <Toolbar> with paddingLeft: theme.spacing(2), paddingRight: theme.spacing(1),
* ToolbarTypoProps props for MUI's <Typography> which wraps Title 
* TableProps props for MUI's Table 
* ...other - currently not used 
 
####  State 
* [order, setOrder], default="none", valid values: "none", "asc", "desc"
* [orderBy, setOrderBy], order column by id -> = *column-id*
* [selected, setSelected], default=[], array of selected items 
* [RawData, setRawData], default=[], internal array of unchanged data 
* [TableData, setTableData], default=[], internal array of possibly changed (sorted etc..) data 

#### Refs   
* none 

#### Effects: 
- none 

#### Customization 
- Component can be customized by using a MUI ThemeProvider 
   - theme.palette.primary.main is used as background color for header row 
   - theme.palette.primary.light is used as background color for even rows
   - theme.palette.secondary.main is used as background color for hovered rows 
- one-time situation customization is currently not yet supported (not yet implemented or is it? props are forwarded, should actually work!?)

#### Limitations/ TODO
- ...