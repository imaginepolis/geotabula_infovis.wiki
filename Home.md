Welcome to the geotabula_infovis wiki!

This is a set of classes to create InfoVis charts. The main class is GeoTabulaInfoVis and the graphs are:
* ODMatrix
* ODMatrixBar

**Usage**

To visualize the matrix, this have to be an array of arrays:
``` 
var myMatrix = [[12, 23, 54, 23],[5, 8, 13, 1],[43, 4, 26, 30],[2, 52, 30, 68]]
```

***ODMatrix***

Create an instance of the class with parameters, and afterwards call ```createODMatrix()```
```
ODMatrix = new GeoTabulaInfoVis.ODMatrix({
		matrix : matrix, //The OD matrix  
		matrixKeys : matrixKeys, // Array with names for each column of matrix
		divOrig : 'od_matrix_chord', // id of div for origin visualization
		divDest : 'od_matrix_chord_dest', // id of div for destination visualization 
		origWidth : 500, // width of div for origin
		origHeight : 500,  // height of div for origin
		destWidth : 500,  // width of div for destination
		destHeight : 500,  // height of div for destination
		onmouseover : callback, //callback for mouse over events
		onmouseout : callback, //callback for mouse out events
		origcolor : "#000", //Origin color for text
		destcolor : "#000", //Destination color for text
});
ODMatrix.createODMatrix();
```

***ODMatrixBar***

Create an instance of the class with parameters, and afterwards call ```create()```
```
ODMatrixBar = new GeoTabulaInfoVis.ODMatrixBar({
		matrix : matrix, //The OD matrix.   
		matrixKeys : matrixKeys, // Array with names for each column of matrix
		div : 'od_matrix_bar', // id of div for the visualization
		width : 500, // width of svg in pixels
		height : 500,  // height of svg in pixels
		onmouseover : callback, //callback for mouse over events
		onmouseout : callback, //callback for mouse out events
		origcolor : "#000", //Origin color for text
		destcolor : "#000", //Destination color for text
		
});
ODMatrixBar.create();
```