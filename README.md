# lab2-machine-learning

# /alex waas here >:D
# alma showed up mf :D, here's some shit explaining k-means

## K-means
K-means repeats two steps, assign and update, until nothing changes. Witten, Frank & Hall describe this loop on p. 139.
1.  Initialise: Pick k starting centroids. The simple way is to pick k of the data points at random.
2.  Assign: For every point, compute the distance to each centroid and give the point the number of the closest one.
3.  Update: For each cluster, move its centroid to the mean of the points now assigned to it (mean of x, mean of y).
4.  Measure: Add up the distance from every point to its own centroid. This is the total distance.
5.  Stop or repeat: If the total distance barely changed since the last round, or you hit max_iter, stop. Otherwise go back to step 2.

## K-means pseudocode:
1. copy data_points so you don't change the caller's DataFrame
2. pick num_clusters random rows as the starting centroids
3. previous_total = infinity
4. repeat up to max_iter times:
    for each point: find the index of the nearest centroid, store it in 'cluster'
    for each cluster c: new centroid = mean of x and mean of y of points with cluster == c
    total = sum of distance(point, its centroid) over all points
    if total < termination_tol OR |previous_total - total| < termination_tol: stop
    previous_total = total
return centroids, data_points, total

## Useful building blocks:
 - data_points.sample(n=num_clusters) or rd.sample(range(len data_points)), num_clusters) for the start, 
 - .itertuples() to loop over points
 - data_points.groupby('cluster')[['x', 'y']].mean() for the update step.
 - np.random.seed(0) makes the figures reproducible


 # ID3
 ## ID3-pseudocode
 split(self):

    # 1. Stoppvillkor: ska noden bli ett löv?
    om entropin i self.target_column är 0          (alla rader har samma svar)
    eller self.height >= self.max_height           (trädet får inte bli högre)
    eller det finns inga kolumner kvar i self.input_columns:
        self.class_name = majoritetsklassen i self.target_column
        avsluta (return)

    # 2. Välj bästa kolumn
    H = entropin i self.target_column
    för varje kolumn A i self.input_names:
        rest = 0
        för varje värde v som finns i kolumn A:
            rader_v = raderna där A == v
            rest += (antal rader_v / antal rader) * entropin i target för rader_v
        vinst(A) = H - rest
    self.split_variable = kolumnen med störst vinst

    # 3. Skapa barnen och fortsätt rekursivt
    för varje värde v i self.split_variable:
        rader_v = raderna där split_variable == v
        barn = Node(height = self.height + 1,
                    max_height = self.max_height,
                    input_columns = indata för rader_v, UTAN split_variable-kolumnen,
                    target_column = target för rader_v,
                    parent = self,
                    parent_split_value = v)
        self.children[v] = barn
        barn.split()


# id3 run 1. Output: 
# 100% training accuracy 
# 14/14 correct classifications
# 0/14 wrong classifications
# max_height = 3

     Outlook  Temp Humidity  Windy Play Golf
0      Rainy   Hot     High  False        No
1      Rainy   Hot     High   True        No
2   Overcast   Hot     High  False       Yes
3      Sunny  Mild     High  False       Yes
4      Sunny  Cool   Normal  False       Yes
5      Sunny  Cool   Normal   True        No
6   Overcast  Cool   Normal   True       Yes
7      Rainy  Mild     High  False        No
8      Rainy  Cool   Normal  False       Yes
9      Sunny  Mild   Normal  False       Yes
10     Rainy  Mild   Normal   True       Yes
11  Overcast  Mild     High   True       Yes
12  Overcast   Hot   Normal  False       Yes
13     Sunny  Mild     High   True        No


Node<1>
  Non leaf node - Parent: None
  Split variable: Outlook
    Child_node: 2, split_value: Rainy
    Child_node: 5, split_value: Overcast
    Child_node: 6, split_value: Sunny
Node<2>
  Non leaf node - Parent: 1
  Split variable: Humidity
    Child_node: 3, split_value: High
    Child_node: 4, split_value: Normal
Node<5>
  Leaf node - Parent: 1, Decision: Yes
Node<6>
  Non leaf node - Parent: 1
  Split variable: Windy
    Child_node: 7, split_value: False
    Child_node: 8, split_value: True
Node<3>
  Leaf node - Parent: 2, Decision: No
Node<4>
  Leaf node - Parent: 2, Decision: Yes
Node<7>
  Leaf node - Parent: 6, Decision: Yes
Node<8>
  Leaf node - Parent: 6, Decision: No



# id3 run 2. Output: 
# max_height = 2 
# Vid höjd 2 tvingas algoritmen att ta ett beslut tidigare och får inte fortsätta dela upp observationerna baserat på Humidity och Windy, trots att dessa innehåller användbar information. Den måste istället välja majoritetsklassen i respektive barnnod. Det är vårt avslutningsvillkor som styr detta.
# training accuracy 71.43% 
# 10 correct classifications and 4 wrong classifications
# the model is too simple to catch all relevant patterns in the dataset. 
# Detta är ett konkret exempel på underfitting.
         Outlook  Temp Humidity  Windy Play Golf
0      Rainy   Hot     High  False        No
1      Rainy   Hot     High   True        No
2   Overcast   Hot     High  False       Yes
3      Sunny  Mild     High  False       Yes
4      Sunny  Cool   Normal  False       Yes
5      Sunny  Cool   Normal   True        No
6   Overcast  Cool   Normal   True       Yes
7      Rainy  Mild     High  False        No
8      Rainy  Cool   Normal  False       Yes
9      Sunny  Mild   Normal  False       Yes
10     Rainy  Mild   Normal   True       Yes
11  Overcast  Mild     High   True       Yes
12  Overcast   Hot   Normal  False       Yes
13     Sunny  Mild     High   True        No


Node<1>
  Non leaf node - Parent: None
  Split variable: Outlook
    Child_node: 2, split_value: Rainy
    Child_node: 3, split_value: Overcast
    Child_node: 4, split_value: Sunny
Node<2>
  Leaf node - Parent: 1, Decision: No
Node<3>
  Leaf node - Parent: 1, Decision: Yes
Node<4>
  Leaf node - Parent: 1, Decision: Yes

 

# id3 run 3. Output: 
# max_height = 4
# tree is identical with run 1. and max_height_ = 3 
# the tree does not grow thanks to our termination check: all_same_answer = Utils.entropy(self.target_column) == 0
# all leaf nodes are already "pure"/clean at the 3:rd height.
# Which means the tree could reach higher height but does not HAVE to. max_height only allows the tree to go higher but does not tvingar den to it. 
# training accuracy 100% 
# 14/14 correct classifications
# 0/14 wrong classifications
# however we cannot say if the tree is overfitting or not since we test on the same data as we train the model on. to know the actual truth of the models accuracy we would have to run test with never before seen data and compare the training accuracy with the test accuracy.

      Outlook  Temp Humidity  Windy Play Golf
0      Rainy   Hot     High  False        No
1      Rainy   Hot     High   True        No
2   Overcast   Hot     High  False       Yes
3      Sunny  Mild     High  False       Yes
4      Sunny  Cool   Normal  False       Yes
5      Sunny  Cool   Normal   True        No
6   Overcast  Cool   Normal   True       Yes
7      Rainy  Mild     High  False        No
8      Rainy  Cool   Normal  False       Yes
9      Sunny  Mild   Normal  False       Yes
10     Rainy  Mild   Normal   True       Yes
11  Overcast  Mild     High   True       Yes
12  Overcast   Hot   Normal  False       Yes
13     Sunny  Mild     High   True        No


Node<1>
  Non leaf node - Parent: None
  Split variable: Outlook
    Child_node: 2, split_value: Rainy
    Child_node: 5, split_value: Overcast
    Child_node: 6, split_value: Sunny
Node<2>
  Non leaf node - Parent: 1
  Split variable: Humidity
    Child_node: 3, split_value: High
    Child_node: 4, split_value: Normal
Node<5>
  Leaf node - Parent: 1, Decision: Yes
Node<6>
  Non leaf node - Parent: 1
  Split variable: Windy
    Child_node: 7, split_value: False
    Child_node: 8, split_value: True
Node<3>
  Leaf node - Parent: 2, Decision: No
Node<4>
  Leaf node - Parent: 2, Decision: Yes
Node<7>
  Leaf node - Parent: 6, Decision: Yes
Node<8>
  Leaf node - Parent: 6, Decision: No


# ID3 run 4. Output:
# we also did a test run on max_height = 1
# training accuracy = 64,29%
# 9/14 correct classifications
# 5/14 wrong classifications
# Since max_height = 1, the root node immediately becomes a leaf node. The model cannot split the dataset using any input features. Instead, it predicts the majority class, which is Yes. This is an example of underfitting because the model is too simple to capture the patterns in the dataset.
       Outlook  Temp Humidity  Windy Play Golf
0      Rainy   Hot     High  False        No
1      Rainy   Hot     High   True        No
2   Overcast   Hot     High  False       Yes
3      Sunny  Mild     High  False       Yes
4      Sunny  Cool   Normal  False       Yes
5      Sunny  Cool   Normal   True        No
6   Overcast  Cool   Normal   True       Yes
7      Rainy  Mild     High  False        No
8      Rainy  Cool   Normal  False       Yes
9      Sunny  Mild   Normal  False       Yes
10     Rainy  Mild   Normal   True       Yes
11  Overcast  Mild     High   True       Yes
12  Overcast   Hot   Normal  False       Yes
13     Sunny  Mild     High   True        No


Node<1>
  Leaf node - Parent: None, Decision: Yes


# Confusion matrix
# True Positive: Modellen säger Yes och facit är Yes.
# True Negative: Modellen säger No och facit är No.
# False Positive: Modellen säger Yes när facit är No.
# False Negative: Modellen säger No när facit är Yes.

modellen = predicted class i grafen
facit = actual class