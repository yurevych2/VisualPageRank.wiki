# Welcome to the ✏️VisualPageRank✏️ wiki!

## Find all the necessary information about our project in the panel on the right 👉



***

### Perhaps before you get acquainted with our project, you would be interested in reading a little about the PageRank algorithm itself:

**In the field of web search, ranking algorithms play a key role in determining the relevance and importance of web pages in response to user queries. One of the pioneering algorithms in this field is the PageRank algorithm introduced by Larry Page and Sergey Brin of Google. But there is one significant problem that the PageRank algorithm faces - the presence of "dangling" links, also known as "hanging nodes". These are web pages with no outbound links, which makes them disconnected from the rest of the web graph. In the original formulation of PageRank, "dangling nodes" could distort the distribution of importance scores on the web, potentially leading to inaccurate rankings.**
**In the context of calculating PageRank, the importance of each web page depends on the collective link structure of the entire network, but the "hanging nodes" are isolated from the rest of the graph and will not receive incoming links. To solve this problem, one approach already exists, which involves redistributing the importance scores of hanging nodes evenly among all nodes in the web graph. This redistribution ensures that the importance scores are preserved and distributed fairly, while maintaining the integrity of the ranking process.**
