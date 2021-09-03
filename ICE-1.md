# ICE-1
## Coding Exercise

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