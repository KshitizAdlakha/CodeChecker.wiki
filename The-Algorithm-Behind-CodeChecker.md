The programming assignments that are being tested are converted to Abstract Syntax Trees (AST) using the 
[JavaParser](javaparser.org). 
They undergo preprocessing in order to standardize the codes in terms of function
names, comments, variable names, data types, class names, etc. Once the preprocessing is done,
we standardize the order of the methods, variables, and classes present in the java file. After this is done, we get transformed files, on which we perform a similarity percent calculation.

### 1. Preprocessing
* Comment removal
* Datatype standardization. All datatypes are converted to type “T”   
* Variable, method, class, and packages name standardization: Replace identifier, method, class, and package names with a standardized name.

### 2. Reordering

After preprocessing is done, the order in which the methods appear in the java file are
ordered based on the number of child nodes, the number of parameters the method contains,
and the data type returned. Next, the variables are sorted on the basis of their types and
given standard names, in the order, they are encountered.

### 3. Similarity Percent Calculation
* Visit each node in the AST
* Obtain the hashcode of each node and store in a HashSet

Repeat steps a and b for the other AST as well.

* Take the intersection of the two HashSets to get the nodes that are common in
both ASTs and store it in a HashSet S.
* Remove the hash codes present in S from the first HashSet and store the
remaining unique hash codes in a HashSet called L.
* Remove the hash codes present in S from the second HashSet and store the
remaining unique hash codes in a HashSet called R.
* Calculate the similarity percent using the formula adapted from Clone DetectionUsing Abstract Syntax Tree1:
 
` Similarity % = ((2 x S.size())/((2 x S.size()) + L.size() + R.size())) x 100 `