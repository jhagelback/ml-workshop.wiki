<h2>Description</h2>
<ul>
<li>In assignment 3 you shall implement a basic search engine for Wikipedia articles</li>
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
	<li>Implement a basic search engine that index all pages in the <em>Wikipedia</em> dataset (see <a href="Datasets">Datasets</a> page)</li>
        <li>Search queries shall only contain single words</li>
        <li>Results shall be ranked using the word frequency metric</li>
        <li>The user shall input the search queries in a web client, and display the search results returned from the server</li>
        <li>Display the top 5 search results with page and rank score</li>
<li>Implement the system using a REST web service where:<br>&nbsp;1) client sends a request to a server<br>&nbsp;2) the server responds with <em>json</em> data<br>&nbsp;3) the <em>json</em> data is decoded and presented in a client GUI</li>
</ul>
</td>
</tr>
<tr>
<td>C-D</td>
<td>
<ul>
	<li>It shall be possible to use search queries of more than one word</li>
	<li>Results shall be ranked using:<br/>score = <em>word_frequency</em> + 0.8 * <em>document_location</em></li>
        <li>Display the top 5 search results with page and rank score</li>
</ul>
</td>
</tr>
<tr>
<td>A-B</td>
<td>
<ul>
	<li>Implement the PageRank algorithm and use it to rank the search results</li>
	<li>Run the algorithm for 20 iterations</li>
        <li>Results shall be ranked using:<br/>score = <em>word_frequency</em> + 0.8 * <em>document_location</em> + 0.5 * <em>pagerank</em></li>
        <li>Display the top 5 search results with page and rank score</li>
</ul>
</td>
</tr>
</tbody>
</table>

<br>
Note that the dataset has been updated, so the results in the last part of the recording is not accurate. The slides PDF has been updated to the new dataset.
<br>&nbsp;

<h2>Test cases</h2>
Here are some test cases you can use to verify that your search engine works correctly.
<br>&nbsp;

<ul>
<li><b>Grade E:</b><br>
<img src="../blob/master/Test cases/A3-E.png?raw=true" width=600></li>
<li><b>Grade C-D:</b><br>
<img src="../blob/master/Test cases/A3-CD.png?raw=true" width=600></li>
<li><b>Grade A-B:</b><br>
<img src="../blob/master/Test cases/A3-AB.png?raw=true" width=600></li>
</ul>
<br>&nbsp;

Note that updating PageRanks can be very slow if implemented with inefficient data structures. As comparison, my Python implementation takes around 4 seconds to update PageRanks. 