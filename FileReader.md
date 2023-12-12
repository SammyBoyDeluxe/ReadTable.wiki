## FileReader

As previously stated our FileReader is an abstract class; It is never instantiated. 
We use static methodology to support that fact. 

### public static String[][] readFile(String pathName) 

readFile initially starts by trying to create a file with the specified pathname. We then proceed to splitting the pathName-string and finding the extension to the file, figuring out which file-read-protocol to run (readCSV(),readJson(),readXML()).

This is done within a try-catch-block to support non-fatal error handling. 
This also means that when we run our private, reader-methods we have already tried constructing the File and know it is valid.

### private static String[][] readCSV(File csvFile)

CSV is an abbreviation of Comma Separated Values.
In the CSV-format all values in a row are demarcated with ',', the row itself is demarcated with \n.
We start by looping the file using a scanner first once, counting up the values and number of rows to prepare a collection of appropriate size. Once the collection (in this case: array) is known to be sufficiently large we can start to insert our values into the data-collection, using limits to account for empty spots.
They are then returned with the first row containing the headers, the following values. In contrast to the standard [row][col]-format I used [x][y] for my arrays. So valueAtPlace = collectionOfValues[x-coordinate (col)][y-corrdinate (row)].


### private static String[][] readJson(File jsonFile)

The JSON-file has exactly the same values that the CSV-file had in a JSON-format. JSON is normally used for object-notation. Seeing that one could see an object as a collection of values in different places (a collection of data in a series of datacells; For example the person-object Samuel1 might have a name that is "Samuel" -> That means in his name column it says "Samuel") the table-interpretation sits close at hand.

1) Use fileRead = Files.readString(jsonFile.getAbsolutePath()) ; Returns the entire file-text as one string
2) fileRead.replaceAll("/s","") ; Removes all whitespaces
3) String[] separatedRows = fileRead.split("(\\}\\,)|(\\}\\])") ; This splits the string on two row-demarcations, the usual one that´s inside the table and separates the rows and the last one which says both end of table and end of values.
4) We have the number of rows. In our particular reader all headers are saved on the first row and the values there after. Hence we need an extra row -> Save in int[] numberOfColsAndRows = {-10 (til assigned), rows+1}. Notice that cols is on index 0 and rows on index 1.
5)Next we want to get rid of the demarcations since we just want what´s between them for our table. String separatedColumnWithoutGarbage = separatedRows[0].replaceAll("\\{ | \\} |  \\[")
6) Next we separate the property name/value-pairs -> String[] propertyNameValuePairs = separatedColumnWithoutGarbage.split(",");
This splits after every property name/value-pair, this should be our number of columns.
-> Save in numberOfColsAndRows = {cols, rows+1}
7) Create headersAndValuesInTable[][] = new String[numberOfColsAndRows[0]][numberOfColsAndRows[1]]. 
8) Create an array capable of storing the separated values once we split(":") ;
String separatedNamesAndValues = new String[2*propertyNameValuePairs.length] (one name one value for each)
9)On first run put the header-names on the first row and start inserting the values thereafter in headersAndValuesInTable[][]







