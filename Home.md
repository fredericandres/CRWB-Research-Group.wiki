# Welcome to the CRWB-RSbench wiki!

## Cooking Recipe Benchmark Initiative for Recommendation Evaluation

### [CRWB Team](https://github.com/fredericandres/CRWB-Research-Group/wiki/CRWB-team)

Abstract:  CRWB RSbench is a benchmarking initiative of CRWB (Cooking Recipe Without Borders) research group dedicated to the evaluation of new algorithms and technologies for cooking recipe recommendation, access, and exploration. It offers tasks to the research community that are related to human and social aspects of cooking recipe and healthy eating decision-making. 


## 1) Goal of CRWB RSbench:

The CRWB Recommendation benchmark focuses on the evaluation of recommendation algorithms to help users in their decision making regarding cooking recipes, ingredients and health related constraints.
CRWB RSbench will evaluate recommendation services defined by an appropriateness function Urec, which predicts the appropriateness of a cooking recipe or ingredient i of a Set of cooking recipes or ingredients I, for a specific user c of a Set of users C: Urec(i,c): C x I -> R+, appropriateness score for a given user c and cooking recipe or ingredient i. 


## 2) What to evaluate:

### 2.1) CRWB Cooking recipes corpus.
The purpose is to be able to evaluate recommendation algorithms of recipe or ingredient and the quality of the results of the recommendation often ranked by relevance and/or recipe complexity.
Fig. 1 introduces the CRWB schema of cooking recipe and CRWBvoc Ontology. CRWB data set is a multi-lingual corpus. CRWB metadata description is following Dublin Core and IPTC photo metadata sets.


![CRWBvoc](https://cloud.githubusercontent.com/assets/9721645/19723389/137aa722-9bb6-11e6-9ba4-25f5ea9f1c9a.png)
### Fig. 1: CRWB Schema and CRWBvoc Ontology

CRWBvoc ontology provides a multi-lingual classification of ingredients and knowledge available in the CRWB cooking recipe corpus based on four dimensions: (i) the general description of each ingredient; (ii) the functional information about the ingredient (its function, etc.), (iii) the structural information about the ingredient (nutritive properties, the relationships among them, dependence, etc.) and finally, (iv) the operational information about the ingredient (how can be used, etc.). Some of this information will be learned from the web, or inferred from the CRWBvoc.  

### Sample of CRWB cooking recipe record in Fig. 2

![Cooking Recipe Record](https://cloud.githubusercontent.com/assets/9721645/19731546/bb8d30de-9bd8-11e6-95d9-2094f3835e1b.png)

### Fig. 2: one CRWB record shown in 4 languages (Japan, English, French, and Portuguese)

It will be important to take into account subjective features (score, level of difficulty, cost, duration).

Volumetry of the Cooking Recipe dataset Seed 2017 in number of Observations  and Recipes:
* Starter dishes (531,531)
*  Meat-based dishes (956, 956)
*  Fish-based dishes (529, 529)
* Vegetable-based dishes (205, 205)
* Dessert (895, 895) 
* Mixed dishes (608, 608)
* Sauces ( to be added, to be added )
* Cheeses (to be added, to be added)

### 2.2) Users: Users profile 

CRWB dataset include the Users profile, behavior, food  interest.

## Personal data
* ID
* Name
* Address
* Sex
* Age
* Relationship status

### Physical features 

* Size
* Weight
* Physical defects

### User type 

* Salaryman, Student, research, etc.

### Languages

### Food Tastes 
* Flavors
* Textures

### Education Level of the education: PhD, etc.

### Occupation

### Socio-cultural aspects
* Behavior patterns, needs, cultural behavior

### Economic aspect

### Vegan/Lacto-Vegetarian/Lacto-ovo vegetarian/ Flexitarian/non-vegan

### Most influential sectors Networks of friends, etc.

### Technological skills

### Cookbook classification (by color, by author's last name, by subject matter, by cookbook size, by usage, by geographic location, by publication date) or no cookbook


### 2.3) Transactions:

 A transaction may describe the context of the recipe recommendation, may refer the recipe or ingredient chosen, and may include the feedback the user has provided, among other things
 We list the types of recommendation to be evaluated by CRWB RSbench

![RSbench purpose](https://cloud.githubusercontent.com/assets/9721645/19717861/a246de9e-9b9d-11e6-900a-2e5afcabfef5.png)

### Figure 3:  Taxonomy of recipe recommendation assessment by CRWB RSbench 

There are 4 metrics defined by CRWB RSbench to evaluate a recipe recommendation system or service: (1) its intelligent behavior, (2)  its knowledge representation, (3) its learning capabilities, and (4) its reasoning mechanism.


## 3. CRWB RSbench service to assess recipe recommendation system


We define the main assessment target of the CRWB RSbench as follows:
* Assessment of the knowledge acquisition mechanism based on learning algorithms.
* Assessment of the knowledge explicit modeling, representing all the knowledge about cooking recipe and ingredient necessary to be recommended.
* Assessment of the reasoning mechanism to infer cooking recipe and ingredient information from the stored CRWB corpus.
* Assessment of the criticality of a recommendation system based on the automatic inference capability of the recommendation algorithms to be evaluated.

### 3.1 CRWB semantic knowledge model 

The main component of the CRWB RSbench is the semantic knowledge model, providing the different types of knowledge for the assessment of the cooking recipe recommendation.This knowledge focuses on the relations between users and recipes. In addition, this knowledge model will be updated because RSbench requires learning mechanisms and a reasoning mechanism to exploit this knowledge.
CRWB knowledge is discovered, based on the transactions analysed by RSbench. This knowledge describes a behavior-based knowledge, and must be discovered using machine-learning technique in order to obtain interesting patterns. This knowledge normally represents the interests of the users. It is important to assess how this knowledge has been learned or discovered, and quality assessment.

### 3.2 CRWB Contextual model

CRWB Contextual model describes the context where the individual is going to make the decision on cooking and ingredient choice, etc.

CRWB Contextual Knowledge
* Environmental conditions
* Space characteristics
* Time: current and historical
* Activities
* Resources and devices
* State
* People

### 3.3 CRWB domain model

this model describes the domain where the recipes will be used: home, restaurant  CRWB domain knowledge is focusing on cooking and nutrition discipline and human activities.


### 3.4 CRWB Critical model

Critical model is defined between the users-recipe  (ratings, critiques) as follows:

Attribute Critical type:
* Behavior patterns Unit and compound critiques
* Trends Directional or replacement
* Opinions Directional or replacement
* Preferences Unit and compound critiques
* Scoring Unit and compound critiques




### 3.5 CRBW RSbench Fuzzy Cognitive Map

RSbench focusses on two levels: (1) a first level containing the concepts inferred, which represent the knowledge about the critiques of the cooking recipe or ingredient, the preferences of the users, the recommendations, among other concepts.  They represent concepts linked to the recommendation evaluation process s (for example quality assessment of interesting recipes or similar recipes), but additionally, other types of concepts about information inferred about the recipes (for example, Users opinions, Recipe scoring). In general, the attributes of the critical model belong to this level, and they reduce the space of candidate recipes.
(2) The second level represents the description of the current situation: the information about the cooking recipes and users, the context, etc. They are defined according to our models presented previously. They are grouped according to the knowledge that is represented (users, recipes, etc.). The relationship between the concepts is according to the causal relation between them. They determine the dependent relationships among the concepts. 

In this way, the first level is the knowledge generated by CRWB RSbench, which can be used in different ways: to assess the recommendation, to discover information about the users, cooking recipe, etc. The second level represents all the knowledge available in a given moment:

The recommendation and preference concepts are examples of features of the critical model.

Critical Model:
* Cooking Recipe of interest:  Usefulness of the Cooking Recipe for the user
* Score : Score or rating that a user associates to the cooking recipe
* Cooking recipe preferred by user: Indicator of priority that a user has for the cooking recipe
* Preferences: User-defined preferences based on its profile information
* Use Level:Indicator of the user interaction with the cooking recipe
* Usability: Indicator of Easeness with which user can use the cooking recipe
* Interoperability: Can the cooking recipe be integrated into different systems or platforms ?
* Similar user: do other users have same characteristics as the active user ?


### 3.6 Evaluation of the recommendation function of a cooking recipe.

Assessment of the Learning process of cooking recipe and related ingredients. RSbench will  evaluate the learning process focusing on two types of target:

* (1)	Assessment of recommendation of a cooking recipe for a given user,  and to assess the inference quality nutrition aspects in a cooking recipe. RSbench will evaluate the quality of inference concepts linked to cooking recipe and ingredient preferences of the users, and the quality of inference concepts linked to the characteristics of the cooking recipes.
* (2)	Assessment of the preferences. RSbench assesses the user concepts and some of the concepts about ingredient  (e.g. ingredient ID, type of ingredient, nutrition goal). The attributes related to the nutrition and health characteristics of the ingredients are important in this case. To define the preferences of a user we need all of its concepts, but to infer the quality of the nutrition and health features, only the user concepts about its physical characteristics (sex, health issue or allergy or disability, etc….) are of interest.


## 4. Evaluation of the learning and reasoning algorithms. 


Reasoning processing include different types of inferences and it does not only impact the recommendation but it impacts the inference of other types of information such as the quality of the learning process. 

List of features to evaluate:

* Validity:  RSbench evaluates if the RS gives explanations to allow users validate the recommendation. For example, ‘‘I recommend five portions of fruit and vegetable due to your diabetes”. Because of your rate of cholesterol, I cannot recommend you to eat Muffins”.

* Comprehension: RSbench determines whether the explanations/recommendations are based on a deep knowledge about the cooking recipe and nutrition.

* Efficiency: RSbench  determines whether the RS reduces the decision making　effort of the users. RSbench evaluate the cognitive effort of the recommendation system.

* Persuasiveness and social translucence: RSbench will evaluate if the IRS can change the behavior of the users. In this sense, recommendations persuasively aim to change the user’s behavior.

* Effectiveness: RSbench assesses whether the recommendations help users for making high-quality decisions.

* Transparency: RSbench checks if the RS provides information at the user to understand the reasoning which it uses to recommend.





 



