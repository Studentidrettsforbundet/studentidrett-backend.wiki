In this project, there is implemented a system that recommends a sport based on a given set of answers to questions of the kind "Would you prefer A or B?" and a scale of 5 points between the choices. A recommendation of the three sports that is the closest in features (will be described further) is returned to the user.

# Models
The models used for this recommendation is a sport-model and a question-model with two possible answers with their own respective features ("labels"). The sport-model defines a name of the sport and associated features ("labels"). An example might be the sport football with labels team, ball games, summer, outdoors, etc. When a user answers e.g. "Do you prefer an activity that is played outdoors or indoors?" with "indoors" then that answer is marked with a weight of 1 on indoors and 0 on outdoors (more information about weights below). 

# Weights
As mentioned earlier, the answers to a preference is on a scale of 5 points (0-4) where 0 is the alternative to the left and 4 is the alternative to the right. This is mapped to a preference-weighting where 0 gives a weight of 1 to left and 0 to right and vice versa for 4. Choosing the middle alternative, i.e. 2, returns a weight of 0.5 to both left and right. In the situation of choosing 1 or 3 the weighting given is 0.75 and 0.25 to the different alternatives depending on which side is closer. In other words, there is a linear weighting-function where all weights per question adds up to 1. 

# Calculation
Now, with a way to assign weights to the preferences of the user and a mapping of each label, all that is left is to compare the features of the answers of the user to the sports that exist in the database. First the labels of each sport is extracted and compared with the labels present in the answer, such that labels not included in the answer also is excluded from the sport (In the case of football with labels outdoors and ball games, and the user only answered a question about outdoors vs. indoors, then the only relevant feature to compare is outdoors/indoors). 

A pretty simplistic implementation of k-Nearest Neighbors (kNN) is then implemented using a simple Euclidean Distance measure on the resulting 1xd-vectors of answers and sport-labels (where d is the amount of relevant labels). Imagine a vector for football that is [1,0] to illustrate the labels [outdoors, indoors] and equivalent for answers from the user. The following formula is then applied to find the distance between the two vectors, with a lower distance being better:

![Euclidean distance](https://latex.codecogs.com/gif.latex?d%28answer%2C%20sport%29%3D%5Csqrt%7B%5Csum_%7Bi%3D1%7D%5Ed%20%28answer_i%20-%20sport_i%29%5E2%7D)

The top three sports with lowest distance measured is then returned, and a confidence-measure should also be included, but this is not implemented yet as we don't see it as necessary at the moment. 
