<h2>Description</h2>
<ul>
<li>In assignment 2 you shall implement clustering on the blogs dataset containing 99 blogs</li>
<li>You can use any programming language you like</li>
<li>You can work alone or in group of two students</li>
<li>You shall present your application and code at an oral examination</li>
</ul>
<br>&nbsp;
<h2>Requirements</h2>
<table>
<thead>
<tr>
<th>Grade</th>
<th>Requirements</th>
</tr>
</thead>
<tbody>
<tr>
<td>E</td>
<td>
<ul>
	<li>Implement K-means Clustering with Pearson similarity</li>
        <li>Run the algorithm on the <em>blog data</em> dataset (see <a href="Datasets">Datasets</a> page) with 5 clusters</li>
<li>The iteration shall stop after a specified number of iterations</li>
        <li>Present the result as a list of clusters and their assignments</li>
<li>Implement the system using a REST web service where:<br>&nbsp;1) client sends a request to a server<br>&nbsp;2) the server responds with <em>json</em> data<br>&nbsp;3) the <em>json</em> data is decoded and presented in a client GUI</li>
</ul>
</td>
</tr>
<tr>
<td>C-D</td>
<td>
<ul>
	<li>Instead of stopping after a specified number of iterations, you shall implement functionality for stopping when no new assignments are made</li>
<li>Each cluster must keep track of the previous assignment, and a check is made if the new cluster assignment matches the previous one</li>
</ul>
</td>
</tr>
<tr>
<td>A-B</td>
<td>
<ul>
	<li>Implement Hierarchical Clustering with Pearson similarity</li>
        <li>Run the algorithm on the <em>blog data</em> dataset</li>
        <li>Present the result as an interactive tree in the client GUI (it shall be possible to expand/collapse branches)</li>
</ul>
</td>
</tr>
</tbody>
</table>
<br>&nbsp;
<h2>Test cases</h2>
Here are some test cases you can use to verify that your system works correctly.
<br>&nbsp;

<b>K-means:</b>
K-means is not deterministic (the results differ between runs), but you usually find related blogs such as the Google and search engine blogs in one cluster as shown here:
<br>&nbsp;

<img src="../blob/master/Test cases/A2-Kmeans.png?raw=true">
<br>&nbsp;

Note that there are some performance improvements you can make to speed up the cluster generation. As comparison, my implementation in Python takes around 3 seconds to generate the clusters and build json response.
<br>&nbsp;

<b>Hierarchical:</b>
Hierarchical clustering always gives the same result. The tree is too large to show here, but if you get the branch shown below it most likely works correctly:
<br>&nbsp;

<img src="../blob/master/Test cases/A2-Hierarchical.png?raw=true">
<br>&nbsp;

Note that there are lots of performance improvements you can make to speed up the tree generation. As comparison, my implementation in Python takes around 5 seconds to generate the tree and build json response.
