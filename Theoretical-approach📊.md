# Basic concept📌

The algorithm assigns initial PageRank values to pages and updates them iteratively by considering the PageRank of linking pages. Pages with more inbound links have a significant impact on the landing page's PageRank. The network structure model is represented by a graph with nodes representing web pages and arrows linking to that webpage.

![image](https://github.com/yurevych2/VisualPageRank/assets/116950111/bfe17c7d-dc41-4209-a354-ba304bd2e138)

We can represent a graph using a stochastic matrix, where each row sums to 1, representing the probabilities of transitioning from one webpage to another.

![image](https://github.com/yurevych2/VisualPageRank/assets/116950111/0b9074c4-91b3-4c19-9171-6d839f332265)

To calculate a webpage's rank, we use vector r to store the rank of all webpages, along with the presence of links to the webpage and the total number of outgoing links. The formula is then used to calculate the rank of each page.

![image](https://github.com/yurevych2/VisualPageRank/assets/116950111/4f4c9149-82cb-4647-bce7-26dd596d9b66)

The rank of A is the sum of the ranks of all the pages which link to it, weighted by a specific link probability taken from matrix M. Now we need to apply to all pages to solve simultaneously as a simple matrix multiplication 

![image](https://github.com/yurevych2/VisualPageRank/assets/116950111/01e3e46e-d6c8-4f32-b08c-c73f19e85f54)

We solve the problem iteratively by updating values in 𝑟 until 𝑟 stops changing. 𝑟 is an eigenvector of matrix M with an eigenvalue of 1. There is also a damping factor:

![image](https://github.com/yurevych2/VisualPageRank/assets/116950111/c39bd1b1-a010-443c-b3c7-d67b6732962f)

d is something between 0 and 1. The effect of it on calculation is about finding a compromise between speed and stability of convergence process. Usually dumping factor is equal to 0.85, which means that there is 85\% chance for anyone to click a link from a webpage that he is currently on and 15\% to go to any random web page on the whole web.


***
# Google matrix📌

The basic concept is good but exactly webpages are not so beautiful as it is shown in the example, so we should use the idea of Google matrix. The formala looks like this:

![image](https://github.com/yurevych2/VisualPageRank/assets/116950111/e1b9db25-19f2-4b50-adab-1a218961939a)

It is the matrix representation of the web graph, where each element $G_{ij}$ represents the probability of transitioning from webpage i to webpage j. $S$ is the stochastic transition matrix and multiplying it by $\alpha$ adjusts these probabilities based on the damping factor. $E$ is a matrix where all elements are 1, $n$ is the total number of webpages. $\frac{1}{n}$ represents the probability of randomly jumping to any page in the web graph. Multiplying it by $1 - \alpha$ adjusts this probability based on the damping factor.





