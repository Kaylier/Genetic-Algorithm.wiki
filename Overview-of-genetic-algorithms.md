# Genetic algorithms
## Main principle
Genetic algorithms are inspired by the natural selection mechanism, well known in biology.
We consider an optimization problem for which the objective function is fast to compute. An individual will be an input of that function, and it's score will be the output. The goal is then to find the individual with the minimal score.

A population is a set of individuals.
A step of the algorithm consist of generating a new population based on the previous one after the following steps : 
- Best individuals among the population are selected. The others are deleted
- The population is extended to it's initial size by adding new individuals resulting from a crossover of two individuals. These individuals are randomly choosen in the initial population.
- Every individual in the population are randomly modified

We distinguish here the three steps : the **selection**, the **crossover** and the **mutation**.

To perform the full algorithm, we start with a random population and repeat many steps. When it is over, the result is the best individual of the population.

As you can see, many points in the algorithm are highly configurable. In the next parts, most known mechanisms will be presented.

## Representation of individuals
First, the individuals have been introduced as abstract entities. Their representation depends of the considered problem ; it can be a double, a vector, an array...

For the sake of genericity, a common choice is to manipulate arrays of bits. This representation has the advantage to be a simple and generic data structure.

Please note that for a given problem, a personalized representation (with floating point numbers for instance) are often better than a binary representation.

## Population
The population size is a hard to predict parameter, and is often choosen empirically.

Several strategies exists : 
- The population has a fixed size during the whole algorithm
- The population has a varying size. The user defines the size to aim in each steps.
- The size is randomly determined
Here, the population will have a fixed size.

## Selection
The elitism selection consist of keeping best individuals from a generation to an other.

## Crossover
The crossover is made between two individuals from the initial population. Best individual are likely to be selected as a parent.

A common crossover consists of cutting individuals at a random point, and concatene the first part of the first individual with the second part of the second individual. It is also possible to cut at two, three or more points.

## Mutation
TODO
