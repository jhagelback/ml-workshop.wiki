<h2>Description</h2>
<ul>
<li>In this task you shall use regression on the <em>GPU benchmark</em> dataset</li>
<li>The dataset can be downloaded at the <a href="Datasets">Datasets</a> page</li>
<li>It is recommended that you watch the Numerical Regression <a href="Lectures">lecture</a> before you start</li>
</ul>
<br>

Regression is a supervised learning problem where the output is a continuous number, for example predicting the price on houses. You can read about regression in Scikit-learn <a href="https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsRegressor.html" target="_blank">here.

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
	<li>Implement code that:

<ul>
<li>Iterate over all 19 training examples, and for each iteration remove one example from the dataset (remember to re-read the dataset each iteration otherwise all examples will be removed in iteration 19)</li>
<li>Train a k-Nearest Neighbor regressor on the remaining 18 examples in the dataset</li>
<li>Predict the benchmark value for the training example you removed</li>
<li>Calculate the absolute difference in the predicted and actual benchmark value</li>
<li>Calculate the average absolute difference over all 19 iterations</li>
</ul>
<li>Experiment with different values for k. Which gives the lowest average difference?</li>
<li>Experiment with removing one attribute at a time. Is the result improved if you remove some attribute?</li>

</li>
</li>
</ul>
</td>
</tbody>
</table>