# Corpus schema revision ([original](https://cloud.githubusercontent.com/assets/9721645/19723389/137aa722-9bb6-11e6-9ba4-25f5ea9f1c9a.png))
Here we take the same approach tooked with the original one but with some other aspects from RSbench builded on top of that such as :
-	Users and their behaviour
-	Multilangual Aspect
This schema is more for general visualisation than actual technical description

# RSbench UML 
Here is a representation of the whole RSbench database under the constraints from the UML. Unlike the previous schema this one is better in a technical aspect (if one would like to make the database) and try a different approach with the data : here, we took an “evolutive” approach because a lot of elements or “general” and you can add a specific “type” to differenciate those “general” elements.
For instance, instead of having a specific table for “odor keywords” or “taste keywords”,  you will only have a “Keyword” table linked to a “KeywordType” table.
