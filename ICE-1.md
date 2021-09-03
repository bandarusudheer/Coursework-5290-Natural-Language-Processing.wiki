'''
ICE-1 9/2/2021
Program to tokenize a web page about SpaceX.
Author(s): Sudheer Bandaru
'''
import urllib.request
import nltk
from bs4 import BeautifulSoup
from nltk.corpus import stopwords
nltk.download('stopwords')
response = urllib.request.urlopen('https://www.spacex.com/')
html = response.read()
soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)
tokens = [t for t in text.split()]
clean_tokens = tokens[:]
sr = stopwords.words('english')
for token in tokens:
if token in stopwords.words('english'):
clean_tokens.remove(token)
frequ = nltk.FreqDist(clean_tokens)
for key,val in frequ.items():
if val > 5:
print(str(key)+ ':' + str(val))
frequ.plot(10,cumulative=False)

