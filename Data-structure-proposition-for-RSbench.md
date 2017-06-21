# Corpus schema revision ([original](https://cloud.githubusercontent.com/assets/9721645/19723389/137aa722-9bb6-11e6-9ba4-25f5ea9f1c9a.png))
Here we take the same approach tooked with the original one but with some other aspects from RSbench builded on top of that such as :
-	Users and their behaviour
-	Multilangual Aspect
This schema is more for general visualisation than actual technical description
![img](https://user-images.githubusercontent.com/25902789/27371171-98747d5a-569a-11e7-911b-3dfbc711b82f.jpg)
# RSbench UML 
Here is a representation of the whole RSbench database under the constraints from the UML. Unlike the previous schema this one is better in a technical aspect (if one would like to make the database) and try a different approach with the data : here, we took an “evolutive” approach because a lot of elements or “general” and you can add a specific “type” to differenciate those “general” elements.
For instance, instead of having a specific table for “odor keywords” or “taste keywords”,  you will only have a “Keyword” table linked to a “KeywordType” table.
![img](https://user-images.githubusercontent.com/25902789/27371289-24d42bd8-569b-11e7-8d71-4802beb93edf.jpg)