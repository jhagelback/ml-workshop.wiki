<h2>Description</h2>
<ul>
<li>In this task you shall classify the Wikipedia 300 dataset (150 articles about Video games, 150 about Programming)</li>
<li>The dataset can be downloaded at the <a href="Datasets">Datasets</a> page</li>
<li>It is recommended that you watch the Naïve Bayes algorithm <a href="Lectures">lecture</a> before you start</li>
</ul>
<br>&nbsp;

For text classification the bag-of-words approach where you convert an article to word counts are typically used. An improvement is TF-IDF (Term Frequency-Inverse Document Frequency) which is used to convert from word counts to word frequencies. TF-IDF is especially useful if the size of the articles varies a lot. Suitable algorithms for text classification are Multinomial Naïve Bayes (MultinomialNB) and Support Vector Machines with linear kernels (LinearSVC).
<br>&nbsp;

You can read about text classification in Scikit-learn <a href="https://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html" target="_blank">here</a> and <a href="https://realpython.com/python-keras-text-classification/" target="_blank">here</a>.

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
	<li>Classify the dataset using MultinomailNB and LinearSVC with the bag-of-words approach</li>
<li>Try both word counts and TF-IDF word frequencies</li>
	<li>Evaluate accuracy using train-test split and cross-validation</li>
</li>
</ul>
</td>
</tr>
</tbody>
</table>