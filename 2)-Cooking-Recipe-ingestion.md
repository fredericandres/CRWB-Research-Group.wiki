Author: Eittipat Kraichingrith, Frederic Andres



# Introduction
Data Ingestion service is the first step for the Cooking recipe data to start its journey. 

Raw recipe data (CSV file) are converted into Linked Open Data as JSON-LD format. There are 3 major steps in the CRWB data ingestion which are File Conversion, LOD Enhancement and LOD Quality Assessment. An example for data ingestion will be described in this section.

First, the input data for a recipe must be a single CSV file with or without JPEG files for its photo. An example of CSV and JPEG input files are shown in Figure 1.


Figure 1 : Example of input data

After a CSV and its related photos has been uploaded, Data Ingestion will collect those files and transform them into JSON-LD structure (Figure 2). In case of JPEG, the actual JPEG file will be modified by adding imageTitle, imageId, imageView and ImageContext into XMP metadata (Figure 3). JSON-LD data is then send to the LOD Enhancement process. 

Figure 2 : Example of JSON-LD



Figure 3 : Example of metadata in JPEG

The objective of LOD Enhancement process is to improve Linked Open Data quality. The improvement can be fixing some mistake from users or add more useful information to the recipe data like Nutrition Estimation (Figure 4). After improvement, recipe data will be sent to LOD Quality Assessment process.

Figure 4 : Example of JSON-LD with improvement
To measure quality of recipe data, rule-based metrics are used. Each metric will be tested against recipe data. Tested results along with recipe quality score is shown in the quality report (Figure 5). 

Figure 5 : Example of recipe quality report

The process of data ingestion has been demostrate above. There are many problems related to this service. Recipe cleaning and improvement are major concern in this work. Data came from users usually contain some mistake which requires effort or additional process to correct them. In case of improvement process, the process such as nutritional estimation may requires high quality recipe ontology in order to create meaningful information to the recipe. Thus, It’s very intersting to study to how to complete the Data Ingestion service.

----------------------------------------------------------------

This report is full example of recipe ingestion process along with JSON-LD enhancement and LOD quality control.

From the beginning, Users collect recipe data into CSV format for recipe content and JPEG format for recipe photos. The CSV file must be named with its recipe ID and must strictly use to the schema as shown in Table 1.

Table 1 : CSV schema
Property
Note
ID
String in start with R follows by numeric.
recipeName
String in multiple languages with language tag.
difficulty
String in multiple languages with language tag.
preparation
Integer represent preparation time in minutes.
cookingTime
Integer represent cooking time in minutes.
price
String in multiple languages with language tag.
portion
Integer represent number of portion.
numberOfIngredients
Integer represent number of total ingredients.
ingredient
Ingredent’s name for the recipe. (First)
volume
Integer represent volumn respect to its metric. (First)
metric
String represent metric. (First)
ingredient
Ingredent’s name for the recipe. (Second)
volume
Integer represent volumn respect to its metric. (Second)
metric
String represent metric. (Second)
….
Limit to 20 ingredients
numberOfPreparationSteps
Integer represent number of total preparation steps.
step
String in multiple languages with language tag. (First)
step
String in multiple languages with language tag. (Second)
...
Limit to 20 steps.
author
Link to Dublin Core metadata
source
Source of the data.
photo author
Link to IPTC metadata
photo
Photo(s) of the recipe.

For JPEG file, all JPEG photos have rule for theirs name which is <ID>_<NAME>_<ZOOM>. (Figure 1) For <ID>, ID is the same as recipe ID but without R as a prefix. The same ID of CSV and photo means the photo is recipe’s photo. Thus, It will be linked together by Data Ingestion service. For <NAME>, name is a name of ingredient itself. For <ZOOM>, Zoom represent photo’s zoom level. The V0 zoom level represent largest photo. V1, V2, …. and Vn represent smaller photos respectively.


Figure 1 : Example of recipe photos naming rule

After prepare recipe data, next step is to upload those files into Owncloud with given username and password (Figure 2). Owncloud is a multi-users file management software that being used as an temporary storage for data ingestion service.


Figure 2 : Example of uploaded file into Owncloud
Data Injection service is an background application that run periodically. Thus, users have been uploaded all recipe files into Owncloud. They have to wait till Data Ingestion is awake and consume their uploaded files. After the Data Ingestion service worked. the recipe files should be disappeared from Owncloud. Otherwise, it means those uploaded data has some critical problems like breaking naming rule or CSV schema. Unfortunately, there is no interface to tell user about the problem at the current project state. User have to contact administrator or related staff in order to investigate what happens with their files.

Suppose all data have been successfully ingested. Processes behind data ingestion can be described as follows (see Figure 3).


Figure 3 : Data Ingestion processes flow

First, Data Ingestion service scans all uploaded files from storage. an uploaded file that not support by the service or breaking naming rule will be ignored and left untouched at this step.

After all files are scanned. CSV files will be converted into Linked Open Data as JSON-LD format respecting to the defined recipe schema model. The Recipe schema (Table 2) was adapted from CSV schema but have a some changed. Some properties based on CSV schema should be converted to array to represent better Linked Open Data structure. Ingredient, volume, and metric are grouped together and form new Ingredient schema (Table 3). In case of step, the step property should be represent in array with order attribute. Thus, new Step schema (Table 4) is formed.

Not only CSV files that need schema, JPEG also needs schema in order to convert them as Linked Open Data. The Photo schema (Table 5) contains Photo ID, URL and some metadata that extracted from photo name.
Table 2 : Recipe schema
Property
Type
Note
ID
String
Recipe ID
recipeName
String


difficulty
String


preparation
Integer


cookingTime
Integer


price
String


portion
Integer


numberOfIngredients
Integer


ingredient
List of Ingredient instances


numberOfPreparationSteps
Integer


step
List of Step instances


author
String


source
String


photo author
String


photo
List of Photo instances



Table 3 : Ingredient schema
Property
Type
Note
ID
String
Ingredient ID
ingredient
String


volume
Integer


metric
String




Table 4 : Step schema
Property
Type
Note
ID
String
Step ID
order
Integer
Order of step
step
String



Table 5 : Photo schema
Property
Type
Note
ID
String
Photo ID
contentURL
String
URL to photo.
Name
String
Photo name without extension.
imageContext
String
Part <NAME> of photo name.
imageView
String
Part <ZOOM> of photo name.
imageId
String
Part <ID> of photo name.

By using all above schemas, Data Ingestion service transforms CSV into Linked Open Data results in JSON-LD structure at the end. In case of JPEG, the actual JPEG file will be modified by adding imageTitle, imageId, imageView and ImageContext into XMP metadata (Figure 4) before send to another process. After finished the File Conversion process, All transformed JSON-LD will be sent to the LOD Enhancement process.


Figure 4 : XMP metadata in uploaded JPEG

The objective of LOD Enhancement process is to improve Linked Open Data quality. The improvement can be fixing some mistake from users or add more useful information to the recipe data like recipe nutrition.

Currently, features of LOD Enhancement is very limited. There are 2 features available. The first enhancement is language enhancement. Language Enhancement works by adding missing language tag at the node. The language tag will be generated from automatic language detection which is a part of Apache Tika [1]. The second feature is closest string matching. The closest string matching is used for correcting value in property that have limited set of string as its actual values. For example, the difficulty property in recipe schema. This property have only 3 valid strings in English languages which are “Easy”, “Normal”, “Hard”. Suppose an input recipe has “Easi” or “Eazy” as a property values, the closest string matching will correct “Easi” or “Eazy” to “Easy” string. The comparison between Before-LOD Enhancement (Figure 5a) and After-LOD Enhancement (Figure 5b) are shown in Figure 5.


Figure 5a : Before-LOD Enhancement


Figure 5b : After-LOD Enhancement

Even Though, there are 2 working features, LOD Enhancement is plan to be use for adding some additional important data such as Nutrition of recipes or ingredients to make our data more useful and easy to use in other applications.

The final process of Data Ingestion is LOD Quality assessment. This process receives JSON-LD data from LOD Enhancement process and applies rule-based testing on each recipe data. Some set of rules has been defined to ensure quality of recipe data (Table 6 - 9). 

Table 6 : Quality metrics on Recipe schema
Property
Quality metric
ID
Must be in format (RXXXXXX where X is integer)

recipeName
Must be string with language specific.

difficulty
Set of limited string in multilanguages. (@en {easy,normal,hard}, @fr{....,...,...} , etc)

preparation
Integer in minutes.

cookingTime
Integer in minutes.

price
Must be a set of limited string in multilanguages. (@en {cheap,moderate,expensive}, @fr{....,...,...} , etc) 

portion
Integer.

numberOfIngredients
Integer equal to number ingredients used in the recipe.

numberOfPreparationSteps
Integer equal to number of steps to produce the recipe dish

author
Must be string with no numeric or sign

source
String.

photo author
String.

Table 7 : Quality metircs on Ingredient schema
Property
Quality metric
ID
Must be in format (IXXXXXX where X is integer)

ingredient
Should exist on ontology

volume
Integer number.

metric
String

Table 8 : Quality metircs on Step schema
Property
Quality metric
ID
Must be in format (SXXXXXX where X is integer)

order
Integer number
Must have lower step node if order > 1

step
String in multiple languages.

Table 9 : Quality metircs on Photo schema
Property
Quality metric
ID
Must be in format (PXXXXXX where X is integer)

URI
Must be valid URI (reachable)

Name
Must be in format (RXXXX_XXXX_XXXX)

imageId
String

imageContext
String

imageView
Must be in format (VXXXX wher e X is integer)

Obviously, rule-based metrics are not enough not measure recipe quality. For example, the  qualitative metrics for price property. The process should have some metrics that can tell the recipe is actual cheap or expensive. Thus, Maybe user voting system to score the property is needed. However, only rules-based metrics is apply on recipe data at the current state of the project.

The common way to represent quality of the data is to represent as a quality score (Qs). The concept of quality score is easy and can be calculate from a following equation.

Qs = iN RiN
N = Number of rules, Ri = rule (i) that return 1 if passed otherwise 0

After all rules has been tested against recipes. There will be a quality report for each recipe to guide users or stakeholders how to improve recipe quality data. The Quality score will be show in a quality report along with each quality metrics. Example quality report is shown in Figure 6.

Figure 6 : Example of quality report

After finished LOD Quality assessment process, All recipes in forms of Linked Open Data will be uploaded into Marmotta and can be viewed as a graph as shown in Figure 7.

Figure 7 : A graph representation of recipe as Linked Open Data

Refs
[1] https://tika.apache.org/
