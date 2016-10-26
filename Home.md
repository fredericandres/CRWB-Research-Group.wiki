Welcome to the CRWB-RSbench wiki!



Cooking Recipe Benchmark Initiative for Recommendation Evaluation

Frederic Andres, Hidetsugu  Nanba

(1)	National Institute of Informatics
(2)	Hiroshima City University


Abstract:  CRWB RSbench is a benchmarking initiative of CRWB research kenkyukai dedicated to the evaluation of new algorithms and technologies for cooking recipe recommendation, access, and exploration. It offers tasks to the research community that are related to human and social aspects of cooking recipe decision-making. 



1) Goal of CRWB RSbench:

The CRWB Recommendation benchmark focuses on the evaluation of the recommendation algorithms to help users in their decision making regarding cooking recipe, ingredient and health related constraints.
CRWB RSbench will evaluate recommendation services defined by an appropriateness function Urec, which predicts the appropriateness of a cooking recipe or ingredient i of a Set of cooking recipes or ingredients I, for a specific user c of a Set of users C: Urec(i): C x I -> R+
RSbench will evaluate how recommender systems will define this appropriateness score for a given user s and cooking recipe or ingredient i. 

2) What to evaluate:

2.1) Cooking recipes: to be recommended. Ranked by relevance and complexity.

Recipe model:

CRWBvoc ontology provides a full description of ingredients based on four dimensions: (i) the general description of each ingredient (name, branches that produce the ingredient, etc.); (ii) the functional information about the ingredient (its function, etc.), (iii) the structural information about the ingredient (nutritive properties, the relationships among them, dependence, etc.) and finally, (iv) the operational information about the ingredient (how can be used, etc.). Some of this information will be learned from the web, or inferred from the CRWBvoc.

General Ingredient attributes
•	 Ingredient ID (I, D)
•	 Name (I. D)
•	Type of ingredient (I, D)
•	Description (I, D)
•	Localization (I, D)
•	Producer of ingredient (I, D)
•	Date of elaboration (I, D)
•	Provider (I, D)
•	Dimension (I,D)
•	Version (I, D)
•	Format (I, D)
•	Components (I, S)
•	Relationship between components (I, S)
•	Constrains (I, S)
•	Technical Requirements (I,S)
•	Goal (I, F)
•	Requirement cover (I, F)

Subjective Attribute
•	Level of use (D, O)
•	Utility (D, O)
•	Punctuation/Qualification (D, O)
•	Type of Problems where can be used (D, O)

2.2) Users: Users profile interests, goals, etc. 


Personal data 
•	ID
•	Name,
•	Address
•	Sex
•	Age
•	Relationship status

Physical features 
•	Size
•	Weight
•	Physical defects
User type 
•	Salaryman, Student, research, etc.
Languages
Food Tastes 
•	Flavors
•	Textures
Education Level of the education: PhD, etc.
Occupation
Socio-cultural aspects
•	Behavior patterns, needs, cultural behavior
Economic aspect
Vegan/Lacto-Vegetarian/Lacto-ovo vegetarian/ Flexitarian/non-vegan
Most influential sectors Networks of friends, etc.
Technological skills
Cookbook classification (by color, by author's last name, by subject matter, by cookbook size, by usage, by geographic location, by publication date) or no cookbook


2.3) Transactions:

We list the Recipe recommendation algorithms to be evaluated



Fig 1: Taxonomy of recipe recommendation assessment

There are 4 metrics defined by CRWB RSbench to evaluate a recipe recommendation system or service: (1) its intelligent behavior, (2)  its knowledge representation, (3) its learning capabilities, and (4) its reasoning mechanism.


3. CRWB RSbench service to assess recipe recommendation system

CRWB RSbench framework for assessing recipe recommender algorithm:

We define the main assessment target of our CRWB RSbench as follows:
•	Assessment of the knowledge acquisition mechanism based on learning algorithms.
•	Assessment of the knowledge explicit modeling, representing all the knowledge about cooking recipe and ingredient necessary to be recommended.
•	Assessment of the reasoning mechanism to infer cooking recipe and ingredient information from the stored CRWB corpus.
•	Assessment of the criticality system based on the automatic inference capability of the recommendation algorithms to be evaluated.

4.1 CRWB semantic knowledge model

The main component of the CRWB RSbench  is the semantic knowledge model, providing the different types of knowledge t for cooking recipe recommendation. This knowledge must be updated because it requires learning mechanisms. 
Finally, in order to
exploit the knowledge, it uses a reasoning mechanism, which
is responsible for recommending items using all the knowledge
available. Now, listed below are the different components of
architecture:

– CRWB Knowledge modeling: CRWB RSbench provides an fuzzy ontology representing the knowledge available in the CRWB cooking corpus. It enables to define reasoning mechanisms. 

User model: personal information (age, gender, profession, and education), preferences, opinions, critiques,




Contextual model: Context where the individual is going to make the decision on cooking and ingredient choice, etc.
CRWB knowledge explains given situation [15,20]. 

CRWB Contextual Knowledge
•	Environmental conditions
•	Space characteristics
•	Time: current and historical
•	Activities
•	Resources and devices
•	State
•	People


Domain model: domain where the recipes will be used: home, restaurant 
CRWB domain knowledge is focusing on cooking and nutrition discipline and human activities, etc. [15,23]. 


F functional information, S structural information, D descriptive information.
I Intrinsic or statics (own).  D  Dynamics (changing properties).

Critical model between the users-recipe  (ratings, critiques)

CRWB knowledge is discovered, based on the transactions analysed by RSbench.  This knowledge focuses on the elations between users and recipes. A transaction may describe the context of the recipe recommendation, may refer the recipe or ingredient chosen, and may include the feedback the user has provided, among other things [9,15]. Normally, this knowledge describes the behavior-based knowledge, and must be discovered using machine-learning technique in order to obtain interesting patterns. This knowledge normally represents the interests of the users.
<assessment of how this knowledge has been learned or discovered, and quality assessment>




Attribute Critical type
•	Behavior patterns Unit and compound critiques
•	Trends Directional or replacement
•	Opinions Directional or replacement
•	Preferences Unit and compound critiques
•	Punctuation Unit and compound critiques

Table 5 Critical model in the RSbench





CRBW RSbench Fuzzy Cognitive Map

RSbench focusses on two levels: (1) the first level contains the concepts inferred, which represent the knowledge about the critiques of the cooking recipe or ingredient, the preferences of the users, the recommendations, among other concepts.  They represent concepts linked to the recommendation evaluation process s (for example quality assessment of interesting recipes or similar recipes), but additionally, other types of concepts about information inferred about the recipes (for example, Users opinions, Recipe scoring). In general, the attributes of the critical model belong to this level, and they reduce the space of candidate recipes.
(2) The second level represents the description of the current situation: the information about the cooking recipes and users, the context, etc. They are defined according to our models presented previously. They are grouped according to the knowledge that is represented (users, recipes, etc.). The relationship between the concepts is according to the causal relation between them. They determine the dependent relationships among the concepts. 

In this way, the first level is the knowledge generated by CRWB RSbench, which can be used in different ways: to recommend, to discover information about the users, cooking recipe, etc. The second level represents all the knowledge available in a given moment:

The recommendation and preference concepts are examples of features of the critical model.

Cooking Recipe of interest 
It refers to the usefulness of the Cooking Recipe for the user
Score 
It refers to score or rating that a user provides to the cooking recipe
Cooking recipe preferred by user
It is the priority that a user has for the cooking recipe
Preferences 
It refers to user-defined preferences based on its profile information
Use Level 
Indicator of the user interaction with the cooking recipe
Usability 
It refers to the ease with which user can use the cooking recipe
Interoperability 

It concerns whether the cooking recipe can be integrated
into different systems or platforms
Similar user 

It concerns whether there are other users with the same characteristics as the active user

Table 6 Inferred CRWB concepts.


Evaluation of the recommendation function of a cooking recipe.


Assessment of the Learning process of cooking recipe and related ingredients. RSbench will  evaluate the learning process focusing on two types of target:

(1)	Assessment of recommendation of a cooking recipe for a given user,  and to assess the inference quality nutrition aspects in a cooking recipe. 
RSbench will evaluate the quality of inference concepts linked to cooking recipe and ingredient preferences of the users, and the quality of inference concepts linked to the characteristics of the cooking recipes.
(2)	Assessment of the preferences. RSbench assesses the user concepts and some of the concepts about ingredient  (e.g. ingredient ID, type of ingredient, nutrition goal). The attributes related to the nutrition and health characteristics of the ingredients are important in this case. To define the preferences of a user we need all of its concepts, but to infer the quality of the nutrition and health features, only the user concepts about its physical characteristics (sex, health issue or allergy or disability, etc….) are of interest.



3. Evaluation of the learning and reasoning algorithms. 


Reasoning processing include different types of inferences and it does not only impact the recommendation but it impacts the inference of other types of information such as the quality of the learning process. 

List of features to evaluate:

– Validity:  RSbench evaluates if the RS gives explanations to allow users validate the recommendation. For example, ‘‘I recommend five portions of fruit and vegetables
due to your diabetes”. Because of your rate of cholesterol, I cannot recommend you to eat Muffins”.

– Comprehension: RSbench determines whether the explanations/recommendations are based on a deep knowledge about the cooking recipe and nutrition.

– Efficiency: RSbench  determines whether the RS reduces the decision making　effort of the users. RSbench evaluate the cognitive effort of the recommendation system.

– Persuasiveness and social translucence: RSbench will evaluate if the IRS can change the behavior of the users. In this sense, recommendations persuasively aim to change the user’s behavior.

– Effectiveness: RSbench assesses whether the recommendations help users for making high-quality decisions.

– Transparency: RSbench checks if the RS provides information at the user to understand the reasoning which it uses to recommend.


References:


[1] Johan Aberg. 2009. An evaluation of a meal planning system: ease of use and perceived usefulness. In Proceedings of the 23rd British HCI Group Annual Conference on People and Computers: Celebrating People and Technology (BCS-HCI '09). British Computer Society, Swinton, UK, UK, 278-287

[2] Corrado Boscarino, Vladimir Nedović, Nicole J. J. P. Koenderink, and Jan L. Top. 2014. Automatic extraction of ingredient's substitutes. In Proceedings of the 2014 ACM International Joint Conference on Pervasive and Ubiquitous Computing: Adjunct Publication (UbiComp '14 Adjunct). ACM, New York, NY, USA, 559-564. DOI=http://dx.doi.org/10.1145/2638728.2641334 

[3] Alan Chamberlain and Chloe Griffiths. 2013. Taste and place: design, HCI, location and food. In Proceedings of the 5th international workshop on Multimedia for cooking & eating activities (CEA '13). ACM, New York, NY, USA, 57-62. DOI=http://dx.doi.org/10.1145/2506023.2506034 

[4] Jingjing Chen and Chong-wah Ngo. 2016. Deep-based Ingredient Recognition for Cooking Recipe Retrieval. In Proceedings of the 2016 ACM on Multimedia Conference (MM '16). ACM, New York, NY, USA, 32-41. DOI: http://dx.doi.org/10.1145/2964284.2964315 

[5] Young-joo Chung. 2012. Finding food entity relationships using user-generated data in recipe service. In Proceedings of the 21st ACM international conference on Information and knowledge management (CIKM '12). ACM, New York, NY, USA, 2611-2614. DOI=http://dx.doi.org/10.1145/2396761.2398704 

[6] Jill Freyne and Shlomo Berkovsky. 2010. Intelligent food planning: personalized recipe recommendation. In Proceedings of the 15th international conference on Intelligent user interfaces (IUI '10). ACM, New York, NY, USA, 321-324. DOI=http://dx.doi.org/10.1145/1719970.1720021

[7] Shihono Karikome and Atsushi Fujii. 2010. A system for supporting dietary habits: planning menus and visualizing nutritional intake balance. In Proceedings of the 4th International Conference on Uniquitous Information Management and Communication (ICUIMC '10). ACM, New York, NY, USA, , Article 56 , 6 pages. DOI=http://dx.doi.org/10.1145/2108616.2108684 

[8] Takuma Maruyama, Yoshiyuki Kawano, and Keiji Yanai. 2012. Real-time mobile recipe recommendation system using food ingredient recognition. In Proceedings of the 2nd ACM international workshop on Interactive multimedia on mobile and portable devices (IMMPD '12). ACM, New York, NY, USA, 27-34. DOI=http://dx.doi.org/10.1145/2390821.2390830 

[9] Han Su, Ting-Wei Lin, Cheng-Te Li, Man-Kwan Shan, and Janet Chang. 2014. Automatic recipe cuisine classification by ingredients. In Proceedings of the 2014 ACM International Joint Conference on Pervasive and Ubiquitous Computing: Adjunct Publication (UbiComp '14 Adjunct). ACM, New York, NY, USA, 565-570. DOI=http://dx.doi.org/10.1145/2638728.2641335

[10] Kyoko Sudo, Kazuhiko Murasaki, Jun Shimamura, and Yukinobu Taniguchi. 2014. Estimating nutritional value from food images based on semantic segmentation. In Proceedings of the 2014 ACM International Joint Conference on Pervasive and Ubiquitous Computing: Adjunct Publication (UbiComp '14 Adjunct). ACM, New York, NY, USA, 571-576. DOI=http://dx.doi.org/10.1145/2638728.2641336 

[11] Martin Svensson, Kristina Höök, and Rickard Cöster. 2005. Designing and evaluating kalas: A social navigation system for food recipes. ACM Trans. Comput.-Hum. Interact. 12, 3 (September 2005), 374-400. DOI=http://dx.doi.org/10.1145/1096737.1096739 

[12] Juergen Wagner, Gijs Geleijnse, and Aart van Halteren. 2011. Guidance and support for healthy food preparation in an augmented kitchen. In Proceedings of the 2011 Workshop on Context-awareness in Retrieval and Recommendation (CaRR '11). ACM, New York, NY, USA, 47-50. DOI=http://dx.doi.org/10.1145/1961634.1961644

[13] Claudia Wagner, Philipp Singer, and Markus Strohmaier. 2014. Spatial and temporal patterns of online food preferences. In Proceedings of the 23rd International Conference on World Wide Web (WWW '14 Companion). ACM, New York, NY, USA, 553-554. DOI: http://dx.doi.org/10.1145/2567948.2576951

[14] Asami Yajima and Ichiro Kobayashi. 2009. "Easy" Cooking Recipe Recommendation Considering User's Conditions. In Proceedings of the 2009 IEEE/WIC/ACM International Joint Conference on Web Intelligence and Intelligent Agent Technology - Volume 03 (WI-IAT '09), Vol. 3. IEEE Computer Society, Washington, DC, USA, 13-16. DOI=http://dx.doi.org/10.1109/WI-IAT.2009.219 


[15] Fulya Yalvaç, Veranika Lim, Jun Hu, Mathias Funk, and Matthias Rauterberg. 2014. Social recipe recommendation to reduce food waste. In CHI '14 Extended Abstracts on Human Factors in Computing Systems (CHI EA '14). ACM, New York, NY, USA, 2431-2436. DOI=http://dx.doi.org/10.1145/2559206.2581226 

 

Appendix:  tasting terms

Acidic 
Acrid 
Aged 
Bitter 
Bittersweet 
Bland 
Burnt 
Buttery 
Chalky 
Cheesy 
Chewy 
Chocolaty 
Citrusy 
Cool 
Creamy 
Crispy 
Crumbly 
Crunchy 
Crusty 
Doughy 
 Dry 
Earthy 
Eggy
Fatty
Fermented 
Fiery 
Fishy 
Fizzy 
Flakey 
Flat 
Flavorful 
Fresh 
Fried 
Fruity 
Full-bodied Gamey 
Garlicky 
Gelatinous
Gingery
Glazed 
Grainy 
Greasy 
Gooey 
Gritty 
Harsh 
Hearty
Heavy
Herbal 
Hot
Icy 
Infused
Juicy
Lean 
Light 
Lemony
Malty 
Mashed 
Meaty 
Mellow 
Mild 
Minty 
Moist 
Mushy 
Nutty 
Oily 
Oniony 
Overripe 
Pasty 
Peppery 
Pickled 
Plain
Powdery
Raw 
Refreshing 
Rich 
Ripe
Roasted 
Robust 
Rubbery 
Runny
Salty 
Sautéed
Savory 
Seared 
Seasoned
Sharp 
Silky 
Slimy 
Smokey
Smothered
Smooth
 Soggy 
Soupy
Sour
Spicy 
Spongy
Sticky 
Stale 
Stringy 
Strong
Sugary or sweet
Sweet-and-sour 
Syrupy 
Tangy 
Tart 
Tasteless 
Tender 
Toasted 
Tough 
Unflavored
Unseasoned 
Velvety
Vinegary
Watery 
Whipped
Woody
Yeasty 
Zesty 
Zingy




Annex 2


Acid
very sour
Acidic
very sour
Astringent
strong and bitter
Bitter
strong sharp taste that is not sweet
bitter-sweet
bitter and sweet
Brackish
slight taste of salt and is therefore not pure
chocolate
chocolate
chocolatey
lot of chocolate
Fiery
your mouth feel very hot when you eat it
Flavored/flavoured
a particular way or of a particular thing
Flavoured
something added to give a particular taste
Hot
a lot of spices that create a burning feeling in your mouth
mature
been left to develop a pleasant strong flavour
Mild
not have a strong taste
Ripe
a strong flavour
Robust
a lot of flavour
Savoury
tasting of salt or spices and not sweet
seasoned
containing seasonings to improve flavour
Sharp
a strong and bitter flavour
Sour
like a lemon
Spicy
a strong hot flavour
sweet-and-sour
both sweet and sour flavours
sweetish
slightly sweet
syrupy
thick, sweet, and sticky
tart
a slightly sour taste
unsalted
not flavoured with salt
watery
pale, or not strong



