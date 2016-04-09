The basic idea behind this project is to analyze the data of stackoverflow website and measure the trending technologies and programming languages. There are following steps involved in doing so: 

1) Download stackoverflow data from stackexchange data dump site : https://archive.org/details/stackexchange. In this analysis only posts.xml file is downloaded.

2) Load the data from posts.xml file to MYSQL database.

3) Perform data preprocessing and put each post in separate txt file.

4) Pass cleaned data in txt files to topic modelling algorithm called LDA(I am using MALLET LDA implementation : http://mallet.cs.umass.edu/).

5) Post process the results obtained from topic modelling.