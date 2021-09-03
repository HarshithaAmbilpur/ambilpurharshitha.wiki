**# ICE-1**
**## Coding Exercise**

`from bs4 import BeautifulSoup
import matplotlib.pyplot as plt
import urllib.request
import nltk
from nltk.corpus import stopwords
response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')
html = response.read()
soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)
tokens = [t for t in text.split()]
clean_tokens = tokens[:]
sr = stopwords.words('english')
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
freq = nltk.FreqDist(clean_tokens)
newfreq = {}
for key,val in freq.items():
    if val > 5:
        newfreq[key] = val

top10 = sorted(newfreq.items(), key = lambda x: x[1], reverse=True)[:10]

#top10
xs = [x[0] for x in top10]
ys = [x[1] for x in top10]

plt.title("frequency")
plt.plot(xs, ys)`

**### Different Visualization for frequency distribution - Bar Graph**

`from bs4 import BeautifulSoup
import matplotlib.pyplot as plt
import urllib.request
import nltk
from nltk.corpus import stopwords
response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')
html = response.read()
soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)
tokens = [t for t in text.split()]
clean_tokens = tokens[:]
sr = stopwords.words('english')
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
freq = nltk.FreqDist(clean_tokens)
newfreq = {}
for key,val in freq.items():
    if val > 5:
        newfreq[key] = val
        
finaldict = {}

top10 = sorted(newfreq.values(), reverse=True)[:10]

for i in top10: 
    for key, val in newfreq.items():
        if newfreq[key] == i:
            finaldict[key] = val
            break
            
plt.xticks(rotation = 90)
plt.xlabel("\nWords")
plt.ylabel("Frequency")
plt.title("Top 10 words in the SpaceX wikipedia webpage based on their frequency\n\n")
plt.bar(finaldict.keys(), finaldict.values())          
`
