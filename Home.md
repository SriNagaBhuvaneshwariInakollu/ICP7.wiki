ICP7
1. Extract the following web URL text using BeautifulSoup https://en.wikipedia.org/wiki/Google2. Save it in input.txt
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7_1.PNG)

3. Apply the following on the text and show output:
a. Tokenization
b. POS
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7%20tokens%2Cpos%20code.PNG)
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7%20tokens%2Cpos%20output.PNG)

c. Stemming
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7%20stemming%20code.PNG)
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7%20stemming%20output.PNG)

d. Lemmatization 
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7%20lemmatization%20code.PNG)
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7%20lemmatization%20code.PNG)

e. Trigram
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7%20trigram.PNG)

f. Named Entity Recognition
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7%20ner.PNG)

4. Change the classifier in the given code to:a.  KNeighborsClassifierand see how accuracy changesb. change the tfidfvectorizer to use bigram and see how the accuracy changes    TfidfVectorizer(ngram_range=(1,2))c. Put argument stop_words='english'and see how accuracy changes
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7.4a.PNG)
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7.4b.PNG)
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7.4c.PNG)
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7.4d.PNG)
![](https://github.com/SriNagaBhuvaneshwariInakollu/ICP7/blob/master/icp7.4e.PNG)
