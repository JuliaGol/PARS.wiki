#examples
All file used/ downloaded in this tutorial are deposed in folder "data".
HMM wrapper

For downloading hmm profiles you can use the same csv file as for clans/families downloading. For hmm profiles you can use also file with the only first column with family names. The header is obligatory. 
```python3
import hmm_download
df = hmm_download.load_data("data/pfam-seq.csv")
families = hmm_download.get_names(df)
hmm_download.download_hmm(families)
```
You can download hmm profiles of a few familes directly from a list of pfam accession numbers.
```python3
family = ["PF00042"] #globin accession number
hmm_download.download_hmm(family)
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
You can print out the object
```python3
print(str(hmmObj))
```
First a few lines of output of code above
```python3
M - match emmision I - insert emmision T - state transition length =107
0	M	{'A': 2.61238, 'C': 4.6652, 'D': 2.90035, 'E': 2.58371, 'F': 3.40111, 'G': 3.24748, 'H': 3.72403, 'I': 2.7102, 'K': 2.54322, 'L': 2.36402, 'M': 3.69264, 'N': 3.13736, 'P': 3.53515, 'Q': 3.009, 'R': 2.70022, 'S': 2.65142, 'T': 2.85255, 'V': 2.54643, 'W': 5.22806, 'Y': 3.67926}
	I	{'A': 2.68618, 'C': 4.42225, 'D': 2.77519, 'E': 2.73123, 'F': 3.46354, 'G': 2.40513, 'H': 3.72494, 'I': 3.29354, 'K': 2.67741, 'L': 2.69355, 'M': 4.2469, 'N': 2.90347, 'P': 2.73739, 'Q': 3.18146, 'R': 2.89801, 'S': 2.37887, 'T': 2.77519, 'V': 2.98518, 'W': 4.58477, 'Y': 3.61503}
	T	{('m', 'm'): 0.36202, ('m', 'i'): 5.18438, ('m', 'd'): 1.21023, ('i', 'm'): 0.61958, ('i', 'i'): 0.77255, ('d', 'm'): 0.0, ('d', 'd'): None}
1	M	{'A': 3.95844, 'C': 5.908, 'D': 4.64135, 'E': 3.68264, 'F': 5.57822, 'G': 4.41507, 'H': 4.15314, 'I': 4.82421, 'K': 1.83396, 'L': 4.12657, 'M': 5.04554, 'N': 3.95512, 'P': 4.73653, 'Q': 3.28421, 'R': 0.51242, 'S': 3.93367, 'T': 4.04003, 'V': 4.53276, 'W': 6.03463, 'Y': 5.01243}
	I	{'A': 2.68618, 'C': 4.42225, 'D': 2.77519, 'E': 2.73123, 'F': 3.46354, 'G': 2.40513, 'H': 3.72494, 'I': 3.29354, 'K': 2.67741, 'L': 2.69355, 'M': 4.2469, 'N': 2.90347, 'P': 2.73739, 'Q': 3.18146, 'R': 2.89801, 'S': 2.37887, 'T': 2.77519, 'V': 2.98518, 'W': 4.58477, 'Y': 3.61503}
	T	{('m', 'm'): 0.01189, ('m', 'i'): 4.83424, ('m', 'd'): 5.55659, ('i', 'm'): 0.61958, ('i', 'i'): 0.77255, ('d', 'm'): 0.60729, ('d', 'd'): 0.78708}
2	M	{'A': 2.43992, 'C': 5.19443, 'D': 3.14718, 'E': 2.64124, 'F': 4.42627, 'G': 3.60321, 'H': 3.85259, 'I': 3.27576, 'K': 2.32439, 'L': 3.01538, 'M': 3.77456, 'N': 2.92043, 'P': 3.84422, 'Q': 1.87692, 'R': 2.9594, 'S': 2.55605, 'T': 2.44207, 'V': 2.80969, 'W': 5.67457, 'Y': 4.10184}
	I	{'A': 2.68618, 'C': 4.42225, 'D': 2.77519, 'E': 2.73123, 'F': 3.46354, 'G': 2.40513, 'H': 3.72494, 'I': 3.29354, 'K': 2.67741, 'L': 2.69355, 'M': 4.2469, 'N': 2.90347, 'P': 2.73739, 'Q': 3.18146, 'R': 2.89801, 'S': 2.37887, 'T': 2.77519, 'V': 2.98518, 'W': 4.58477, 'Y': 3.61503}
	T	{('m', 'm'): 0.0099, ('m', 'i'): 5.01569, ('m', 'd'): 5.73804, ('i', 'm'): 0.61958, ('i', 'i'): 0.77255, ('d', 'm'): 0.62375, ('d', 'd'): 0.76772}
```