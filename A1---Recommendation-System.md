<h2>Description</h2>
<ul>
<li>In assignment 1 you shall implement a recommendation system for the movies data set</li>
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
	<li>Build a recommendation system that can find similar users and find recommendations for 
a user, using the <em>movies large</em> dataset (see <a href="Datasets">Datasets</a> page)</li>
<li>You can verify that your application works by using the example dataset from the lecture (see <a href="Datasets">Datasets</a> page)</li>
        <li>Use Euclidean distance as similarity measure</li>
<li>Implement the system using a REST web service where:<br>&nbsp;1) client sends a request to a server<br>&nbsp;2) the server responds with <em>json</em> data<br>&nbsp;3) the <em>json</em> data is decoded and presented in a client GUI</li>
</li>
</ul>
</td>
</tr>
<tr>
<td>C-D</td>
<td>
<ul>
	<li>Implement the Pearson Correlation similarity measure</li>
        <li>It shall be possible to select which measure to use from the client GUI</li>
</li>
</ul>
</td>
</tr>
<tr>
<td>A-B</td>
<td>
<ul>
	<li>Implement functionality for pre-generating an Item-Based Collaborative Filtering table by 
transforming the original data set</li>
        <li>Use the pre-generated table to implement a second way of finding recommendations for 
a user</li>
<li>You shall only use Euclidean distance as similarity measure</li>
        <li>It shall be possible to select how to find recommendations from the client GUI 
(Item-Based or User-Based)</li>
</ul>
</td>
</tr>
</tbody>
</table>

<br>&nbsp;
<h2>Test cases - small example dataset</h2>
Here are some test cases for the small example dataset you can use to verify that your system works correctly.
<br>&nbsp;

<ul>
<li>Find recommended movies for user <em>Mike</em> using <em>Euclidean distance</em>:<br>
<img src="../blob/master/Test cases/A1-small-Ex1.png?raw=true"></li>
<li>Find recommended movies for user <em>Mike</em> using <em>Pearson similarity</em>:<br>
<img src="../blob/master/Test cases/A1-small-Ex2.png?raw=true"></li>
<li>Find recommended movies for user <em>Mike</em> using <em>Item-based filtering</em>:<br>
<img src="../blob/master/Test cases/A1-small-Ex3.png?raw=true"></li>
</ul>

<h2>Test cases - large dataset</h2>
Here are some test cases for the larger dataset you can use to verify that your system works correctly.
<br>&nbsp;

<ul>
<li>Find recommended movies for user <em>Angela</em> using <em>Euclidean distance</em>:<br>
<img src="../blob/master/Test cases/A1-Ex1.png?raw=true"></li>
<li>Find recommended movies for user <em>Will</em> using <em>Pearson similarity</em>:<br>
<img src="../blob/master/Test cases/A1-Ex2.png?raw=true"></li>
<li>Find recommended movies for user <em>Andy</em> using <em>Item-based filtering</em>:<br>
<img src="../blob/master/Test cases/A1-Ex3.png?raw=true"></li>
</ul>