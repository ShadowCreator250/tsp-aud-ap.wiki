# Example points:
1. ![1st Screenshot of the YT Video - 12 points](https://imgur.com/qLVo1kg.jpg)
- ~2080x1170px canvas
- each point has a diameter of 33px
- (left top corner is (0;0)): 
```
506;392
656;401
974;392
562;516
1793;506
740;625
1091;626
1442;626
974;743
1325;860
740;977
1325;977
```
2. ![2nd Screenshot of the YT Video - 20 points](https://imgur.com/rWNWkb5.jpg)


# The brute force method
With 12 points, the computation time is reasonably long. With 13, not so much anymore. That's because the number of solutions is `(n-1)! / 2`.  
A short table of what that means:

Number of Points | Number solutions
---------------- | ----------------
3 | 1
4 | 3
5 | 12
6 | 60
7 | 360
8 | 2520
9 | 20160
10 | 181440
11 | 1814400
12 | 19958400
13 | 239500800
14 | 3113510400
15 | 43589145600
16 | 653837184000
17 | 10461394944000
18 | 177843714048000
19 | 3201186852864000
20 | 60822550204416000

## brute force code:
```cs
public void Solve() {
  // Call with length -1 to keep one element fixed in place. This avoids wasting time 
  // evaluating tours that are identical except for beginning at a different point
  GenerateSolutions(indices, indices.Length - 1);
}

// Heap's algorithm for generating all permutations
void GenerateSolutions(int[] indices, int n) {
  if (n == 1) {
    Evaluatesolution();
  } else {
    for (int i = 0; i < n; i++) {
      GenerateSolutions(indices, n - 1);
      int swapIndex = (n % 2 == 0) ? i: 0;
      (indices[swapIndex], indices[n-1]) = (indices[n-1], indices [swapIndex]);
    }
  }
}

void EvaluateSolution() {
  // Ignore solutions which are just the reverse of another solution
  if (indices[0] < indices[indices.Length - 2]) {

    // Calculate length of the path (including returning to start point)
    float tourDst = 0;
    for (int i = 0; i < indices.Length; i++) {
      int nextIndex = (i + 1) % indices.Length;
      tourDst += LookUpDistance(indices[i], indices[nextIndex]);
    }

    // Save the path indices if this is the best solution found so far
    if (tourDst < bestTourDst) {
      bestTourDst = tourDst;
      System.Array.Copy(indices, bestTourIndices, indices.Length
    }
  }
}
```

# Ant Colony Optimization
Inspired by foraging behavior of ants.  
A virtual ant is placed at one of the points, and it picks a new point to travel to that it hasn't visited yet and prefers a point nearby while doing so.
Each points' desirability is calculated as 1 over the distance raised to some power. The higher the power, the more it prefers nearby points.  
The final decision is made at random, but the probabilities are weighted based on that desirability.
```cp
float dst = distances[currentIndex, potentialNextIndex];
float desirability = Pow(1/dst, dstPower);
```
After the ant has visited each point, the steps can be retraced and a final connection between end and starting point is added. This will not result in an ideal path, but it is a start.  
To make the result better, we let multiple ants do the exploring simultaneously. After all ants finished their journey, we'll score each of their paths by how good they are and these will act like pheromone trails (in an ant simulation) to help the next round of ants.  
So each ant chooses the next point in its path probabilistic, based on the distance to the point and the strength of the pheromone trail there.
```cp
float dst = distances[currentIndex, potentialNextIndex];
float pheromoneStrength = pheromoneTrails[currentIndex, potentialNextIndex];
float desirability = Pow(1/ dst, dst Power ) * Pow( pheromoneStrength, pheromonePower);
```

With 20 points, less than 100 ants and after only a split second we have a solution. Way better than the 6 centuries with the brute force method. We can not determine tho if it is the best possible solution.

There are a bunch of parameters that control this simulation, and finding the best combination is not easy and requires a bit of trial and error. Here are Sebastian's parameters:
```cp
[Header("Ant Colony Optimization Settings")]
// Controls the extent to which ants will prefer nearby points.
// Too high and algorithm will essentiall be a greedy search,
// but too low and the search will likely stagnate.
public float dstPower = 4;

// Controls how likely each ant will be to follow the same paths
// as the ants be fore it. Too high and algorithm will keep searching
// the same path, too low and it will search too many paths.
public float pheromonePower = 1;

// Intensity of pheromone trail
public float pheremoneIntensity = 10;

// Initial pheromone strength along all paths
// (otherwise initial probabilities will all be zero)
public float initialPheremoneIntensity = 1;

// Proportion of pheromone to evaporate each step
public float evaporationRate = 0.3f;

// Number of ants in each group
public int numAnts = 20;
```

## Comparison CSV to brute force algorithm result
![Comparison CSV to brute force algorithm result](https://imgur.com/uVQfHCl.jpg)