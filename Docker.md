<h2>Jupyter Docker image</h2>
You can use Docker instead of installing all software on your laptop:
<br>&nbsp;

<ol>
<li>Run the Jupyter TensorFlow notebook and attach the notebooks directory by running the following command in a terminal:<br>
<code>docker run --rm -p 8888:8888 -v [put your local notebooks path here]:/home/jovyan jupyter/tensorflow-notebook</code></li>
<li>Copy the URL you see in the terminal (http://127.0.0.1:8888/?token=...) and paste it in a web browser</li>
<li>Now you are ready to start hacking!</li>
</ol>

<h2>Other kernels</h2>
There are other kernels you can use when needed:
<br>&nbsp;

<b>R:</b>

<code>docker run --rm -p 8888:8888 -v [put your local notebooks path here]:/home/jovyan jupyter/R-notebook</code>
<br>&nbsp;

Jupyter Notebook with R support.
<br>&nbsp;

<b>Java:</b>

<code>docker run --rm -p 8888:8888 -v [put your local notebooks path here]:/home/jovyan jbindinga/java-notebook</code>
<br>&nbsp;

Jupyter Notebook with Java support.
<br>&nbsp;

<b>Jupyter extended:</b>

<code>docker run --rm -p 8888:8888 -v [put your local notebooks path here]:/home/jovyan jhagelback/jupyter-ext</code>
<br>&nbsp;

Extended Jupyter Tensorflow notebook (available at <a href="https://hub.docker.com/r/jhagelback/jupyter-ext" target="_blank">Docker Hub</a>) with some additional packages:<br>
<ul>
<li>XGBoost, OpenCV, mtcnn, gensim, pyod, import-ipynb</li>
</ul>