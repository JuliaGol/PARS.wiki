#examples
All file used/ downloaded in this tutorial are deposed in folder "data".
HMM wrapper
for downloading hmm profiles you can use the same csv file as for clans/families downloading. For hmm profiles you can use also file with the only first column with family names. The header is obligatory. 
```python3
import hmm_download
df = hmm_download.load_data("data/pfam-seq.csv")
families = hmm_download.get_names(df)
hmm_download.download_hmm(families)
```
The hmm profile flatfile downloaded from pfam could be wraped into object. The metod get_length() returns the number of positions in the profile. 
```python3
import hammer_to_object
hmmObj = hammer_to_object.file_to_object("data/RBFA.hmm")
print(hmmObj.get_length())
```
The output of code above
```python3
106
```
The object could be modified by adding a new position with following match emission probabilities and insert emission probabilities of all aminoacids, and transaction states probabilities of all states represented by a dictionary. All probabilities should be represented as -log 0.25 of probability.
```python3
m = {'A': 2.61238, 'C': 4.6652, 'D': 2.90035, 'E': 2.58371, 'F': 3.40111, 'G': 3.24748, 'H': 3.72403, 'I': 2.7102, 'K': 2.54322, 'L': 2.36402, 'M': 3.69264, 'N': 3.13736, 'P': 3.53515, 'Q': 3.009, 'R': 2.70022, 'S': 2.65142, 'T': 2.85255, 'V': 2.54643, 'W': 5.22806, 'Y': 3.67926}
i = {'A': 2.68618, 'C': 4.42225, 'D': 2.77519, 'E': 2.73123, 'F': 3.46354, 'G': 2.40513, 'H': 3.72494, 'I': 3.29354, 'K': 2.67741, 'L': 2.69355, 'M': 4.2469, 'N': 2.90347, 'P': 2.73739, 'Q': 3.18146, 'R': 2.89801, 'S': 2.37887, 'T': 2.77519, 'V': 2.98518, 'W': 4.58477, 'Y': 3.61503}
t = {('m', 'm'): 0.36202, ('m', 'i'): 5.18438, ('m', 'd'): 1.21023, ('i', 'm'): 0.61958, ('i', 'i'): 0.77255, ('d', 'm'): 0.0, ('d', 'd'): None}
hmmObj.add_position(m, i, t)
hmmObj.get_length()
```
The output of code above
```python3
107
```
print(str(hmmObj))