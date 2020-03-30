<h2>Description</h2>
<ul>
<li>In this task you shall implement clustering on the blogs dataset containing 99 blogs</li>
<li>You can use any programming language you like</li>
<li>It is recommended that you watch the Clustering <a href="Lectures">lecture</a> before you start</li>
</ul>
<br>&nbsp;
<h2>Objectives</h2>
<table>
<thead>
<tr>
<th>Subtask</th>
<th>Objectives</th>
</tr>
</thead>
<tbody>
<tr>
<td><b>1</b></td>
<td>
<ul>
	<li>Implement K-means Clustering with Pearson similarity</li>
        <li>Run the algorithm on the <em>blog data</em> dataset (see <a href="Datasets">Datasets</a> page) with 5 clusters</li>
<li>The iteration shall stop after a specified number of iterations, or when no new assignments are made between two iterations</li>
        <li>Present the result as a list of clusters and their assignments</li>
<li>Implement the system using a REST web service where:<br>&nbsp;1) client sends a request to a server<br>&nbsp;2) the server responds with <em>json</em> data<br>&nbsp;3) the <em>json</em> data is decoded and presented in a client GUI</li>
</ul>
</td>
</tr>
<tr>
<td><b>2</b></td>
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
