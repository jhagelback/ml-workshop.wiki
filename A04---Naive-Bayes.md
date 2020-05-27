<h2>Description</h2>
<ul>
<li>In this task you shall implement the Naïve Bayes machine learning algorithm and use it on some datasets</li>
<li>It can be implemented in any programming language you like</li>
<li>It is recommended that you watch the Naïve Bayes algorithm <a href="Lectures">lecture</a> before you start</li>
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
	<li>Implement the Naïve Bayes algorithm, using the code structure below (you are allowed to add more classes and methods if needed)
</li>
<li>Implement code for generating confusion matrices, using the code structure below</li>
<li>Train the model on the <em>Iris</em> and <em>Banknote authentication</em> datasets (see <a href="Datasets">Datasets</a> page)</li>
<li>Calculate classification accuracies for both datasets (use all data for both training and testing)</li>
</ul>
</td>
</tr>
<tr>
<td><b>2</b></td>
<td>
<ul>
<li>Implement code for n-fold cross-validation, using the code structure below</li>
<li>It shall be possible to use 3, 5 or 10 folds (it is okay if your implementation supports other folds)</li>
<li>Calculate accuracy score for 5-fold cross-validation on both datasets</li>
</ul>
</td>
</tr>
</tbody>
</table>

<br>&nbsp;
<h3>Code structure requirements</h3>
<table>
<thead>
<tr>
<th>NaiveBayes class</th>
</tr>
</thead>
<tbody>
<tr>
<td><font color="red">void</font> fit ( <font color="blue">X:float[][]</font>, <font color="blue">y:int[]</font> )</td>
<td><em>Trains the model on input examples X and labels y</em></td>
</tr>
<tr>
<td><font color="red">int[]</font> predict ( <font color="blue">X:float[][]</font> )</td>
<td><em>Classifies examples X and returns a list of predictions</em></td>
</tr>
</table>
<br>

<table>
<thead>
<tr>
<th>Other methods</th>
</tr>
</thead>
<tbody>
<tr>
<td><font color="red">float</font> accuracy_score ( <font color="blue">preds:int[]</font>, <font color="blue">y:int[]</font> )</td>
<td><em>Calculates accuracy score for a list of predictions</em></td>
</tr>
<tr>
<td><font color="red">int[][]</font> confusion_matrix ( <font color="blue">preds:int[]</font>, <font color="blue">y:int[]</font> )</td>
<td><em>Generates a confusion matrix and returns the result as an integer matrix</em></td>
</tr>
<tr>
<td><font color="red">int[]</font> crossval_predict ( <font color="blue">X:float[][]</font>, <font color="blue">y:int[]</font>, <font color="blue">folds:int</font>  )</td>
<td><em>Runs n-fold cross-validation and returns a list of predictions</em></td>
</tr>
</table>
<br>&nbsp;
<h2>Test cases</h2>
You can verify your results with the results in <a href="http://aiguy.000webhostapp.com/webml/experimenter.html" target="_blank">Web ML Experimenter</a>. The <em>Iris</em> dataset is built-in in Web ML (click the <em>Try Iris dataset</em> button), and the <em>Banknote authentication</em> can be uploaded from the csv file. Note that the cross-validation results can differ slightly due to differences in how the data is split into folds, but the accuracy you get should be almost similar to the accuracy in Web ML.
