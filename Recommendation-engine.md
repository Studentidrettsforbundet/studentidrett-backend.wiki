In this project, there is implemented a system that recommends a sport based on a given set of answers to questions of the kind "Would you prefer A or B?" and a scale of 5 points between the choices. A recommendation of the three sports that is the closest in features is returned to the user.

# Models
The models used for this recommendation is a sport-model and a question-model with two possible answers with their own respective features ("labels"). The sport-model defines a name of the sport and associated features ("labels"). An example might be the sport football with labels team, ball games, summer, outdoors, etc. When a user answers e.g. "Do you prefer an activity that is played outdoors or indoors?" with "outdoors" then that answer is marked with a weight of 1 on outdoors and 0 on indoors. This also is a limitation of the engine, as the current model only keeps a binary set of features (either a sport has this label or not) which is to be proposed as an improvement for further refinement of the engine.

# Weights
As mentioned earlier, the answers to a preference is on a scale of 5 points (0-4) where 0 is the alternative to the left and 4 is the alternative to the right. This is mapped to a preference-weighting where 0 gives a weight of 1 to left and 0 to right and vice versa for 4. Choosing the middle alternative, i.e. 2, returns a weight of 0.5 to both left and right. In the situation of choosing 1 or 3 the weighting given is 0.75 and 0.25 to the different alternatives depending on which side is closer. In other words, there is a linear weighting-function where all weights per question adds up to 1. 

# Calculation
Now, with a way to assign weights to the preferences of the user and a mapping of each label, all that is left is to compare the features of the answers of the user to the sports that exist in the database. First the labels of each sport is extracted and compared with the labels present in the answer, such that labels not included in the answer also is excluded from the sport (In the case of football with labels outdoors and ball games, and the user only answered a question about outdoors vs. indoors, then the only relevant feature to compare is outdoors/indoors).

A pretty simplistic implementation of k-Nearest Neighbors (kNN) is then done using a simple Euclidean Distance measure on the resulting 1xd-vectors of answers and sport-labels (where d is the amount of relevant labels). 
The following formula is then applied to find the distance between the two vectors, with a lower distance being better:

![Euclidean distance](https://latex.codecogs.com/gif.latex?distance%28answer%2C%20sport%29%20%3D%20%5Csqrt%7B%5Csum_%7Bi%3D1%7D%5Ed%20%28answer_i%20-%20sport_i%29%5E2%7D)

Take for example football with labels outdoors and ball games. The user answer that they prefer outdoors activities with a weighting of 0.75. This implies that the opposite, indoor activities, gets a weighting of 0.25. When applying this to extract the relevant features of the sports, in the case of football, the label ball games is ignored, and the label indoors is added to the resulting vector with a weighting of 0. This means that the labels present on football in this given case is outdoors and indoors, with a respective weighting of 1 and 0. The labels of the answer are now in equal format to the sport, with a respective weighting of 0.75 and 0.25. This results in the vector for football being [1,0] and the vector for answer being [0.75,0.25], which in turn results in the following distance-measure:

![Example_euclidean](https://latex.codecogs.com/gif.latex?%5Cdpi%7B150%7D%20%5Csmall%20distance%28%5B0.75%2C0.25%5D%2C%20%5B1%2C0%5D%29%20%3D%20%5Csqrt%7B%280.75-1%29%5E2%20&plus;%20%280.25-0%29%5E2%7D%20%3D%20%5Csqrt%7B0.125%7D%20%5Capprox%200.354)

The same answer is then compared to all sports in the database with the same algorithm as above, and the top three sports with lowest distance measure is returned. A confidence-measure should also be included, but this is not implemented yet as we don't see it as necessary at the moment. 
