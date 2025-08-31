# What is 'K' in K Nearest Neighbour?
In the k-Nearest Neighbours algorithm k is just a number that tells the algorithm how many nearby points or neighbors to look at when it makes a decision.

Example: Imagine you're deciding which fruit it is based on its shape and size. You compare it to fruits you already know.

If k = 3, the algorithm looks at the 3 closest fruits to the new one.
If 2 of those 3 fruits are apples and 1 is a banana, the algorithm says the new fruit is an apple because most of its neighbors are apples.
How to choose the value of k for KNN Algorithm?
The value of k in KNN decides how many neighbors the algorithm looks at when making a prediction.
Choosing the right k is important for good results.
If the data has lots of noise or outliers, using a larger k can make the predictions more stable.
But if k is too large the model may become too simple and miss important patterns and this is called underfitting.
So k should be picked carefully based on the data.
# 1. Euclidean Distance
* Euclidean distance is defined as the straight-line distance between two points in a plane or space. You can think of it like the shortest path you would walk if you were to go directly from one point to another.

<img width="419" height="53" alt="image" src="https://github.com/user-attachments/assets/ac0518a1-4453-4df8-aa91-e5cdd4779d94" />

# 2. Manhattan Distance
* This is the total distance you would travel if you could only move along horizontal and vertical lines like a grid or city streets. It’s also called "taxicab distance" because a taxi can only drive along the grid-like streets of a city.

<img width="419" height="53" alt="image" src="https://github.com/user-attachments/assets/97b81c08-376c-45d3-8ea1-c938be732a09" />

# 3. Minkowski Distance
* Minkowski distance is like a family of distances, which includes both Euclidean and Manhattan distances as special cases.

<img width="419" height="53" alt="image" src="https://github.com/user-attachments/assets/1e2edfaa-7f04-429b-a2d3-345cc4ca4ed9" />

From the formula above, when p=2, it becomes the same as the Euclidean distance formula and when p=1, it turns into the Manhattan distance formula. Minkowski distance is essentially a flexible formula that can represent either Euclidean or Manhattan distance depending on the value of p.

# Working of KNN algorithm
Thе K-Nearest Neighbors (KNN) algorithm operates on the principle of similarity where it predicts the label or value of a new data point by considering the labels or values of its K nearest neighbors in the training dataset.

<img width="1000" height="393" alt="image" src="https://github.com/user-attachments/assets/c84c813f-500b-4a43-b7ea-0dec5dfa0528" />

# Step 1: Selecting the optimal value of K
* K represents the number of nearest neighbors that needs to be considered while making prediction.
# Step 2: Calculating distance
* To measure the similarity between target and training data points Euclidean distance is widely used. Distance is calculated between data points in the dataset and target point.
# Step 3: Finding Nearest Neighbors
* The k data points with the smallest distances to the target point are nearest neighbors.
# Step 4: Voting for Classification or Taking Average for Regression
* When you want to classify a data point into a category like spam or not spam, the KNN algorithm looks at the K closest points in the dataset. These closest points are called neighbors. The algorithm then looks at which category the neighbors belong to and picks the one that appears the most. This is called majority voting.
* In regression, the algorithm still looks for the K closest points. But instead of voting for a class in classification, it takes the average of the values of those K neighbors. This average is the predicted value for the new point for the algorithm.

It shows how a test point is classified based on its nearest neighbors. As the test point moves the algorithm identifies the closest 'k' data points i.e. 5 in this case and assigns test point the majority class label that is grey label class here.

