#examples
All used/downloaded files in this tutorial are deposed in folder "data".
## HMM wrapper
### Downloading and modifying HMM files
For downloading hmm profiles you can use the same csv file as for clans/families downloading. For hmm profiles you can use also file with the only first column with family names. The header is obligatory. 
```python3
import hmm_download
df = hmm_download.load_data("data/pfam-seq.csv")
families = hmm_download.get_names(df)
hmm_download.download_hmm(families, "hmm_folder")
```
You can download hmm profiles of a few families directly from a list of pfam accession numbers.
```python3
family = ["PF00042", "PF00002"] #globin and 7tm_2 pfam accession numbers
hmm_download.download_hmm(family, "hmm_folder")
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
And a few last:
```python3
104	M	{'A': 3.00537, 'C': 4.49267, 'D': 5.02193, 'E': 4.34511, 'F': 3.57469, 'G': 4.34208, 'H': 4.6971, 'I': 1.77967, 'K': 3.8431, 'L': 1.05663, 'M': 3.40928, 'N': 4.47282, 'P': 4.68707, 'Q': 4.3973, 'R': 4.29369, 'S': 3.54171, 'T': 3.32004, 'V': 1.81012, 'W': 5.19828, 'Y': 4.02355}
	I	{'A': 2.68618, 'C': 4.42225, 'D': 2.77519, 'E': 2.73123, 'F': 3.46354, 'G': 2.40513, 'H': 3.72494, 'I': 3.29354, 'K': 2.67741, 'L': 2.69355, 'M': 4.2469, 'N': 2.90347, 'P': 2.73739, 'Q': 3.18146, 'R': 2.89801, 'S': 2.37887, 'T': 2.77519, 'V': 2.98518, 'W': 4.58477, 'Y': 3.61503}
	T	{('m', 'm'): 0.21985, ('m', 'i'): 5.04404, ('m', 'd'): 1.65596, ('i', 'm'): 0.61958, ('i', 'i'): 0.77255, ('d', 'm'): 0.84782, ('d', 'd'): 0.55922}
105	M	{'A': 3.94394, 'C': 5.17609, 'D': 5.86609, 'E': 5.28099, 'F': 2.36857, 'G': 5.28582, 'H': 5.53401, 'I': 1.63831, 'K': 5.13178, 'L': 0.68966, 'M': 3.17055, 'N': 5.43322, 'P': 5.35882, 'Q': 5.0194, 'R': 4.89845, 'S': 4.66043, 'T': 4.14875, 'V': 2.848, 'W': 5.59551, 'Y': 4.56367}
	I	{'A': 2.68618, 'C': 4.42225, 'D': 2.77519, 'E': 2.73123, 'F': 3.46354, 'G': 2.40513, 'H': 3.72494, 'I': 3.29354, 'K': 2.67741, 'L': 2.69355, 'M': 4.2469, 'N': 2.90347, 'P': 2.73739, 'Q': 3.18146, 'R': 2.89801, 'S': 2.37887, 'T': 2.77519, 'V': 2.98518, 'W': 4.58477, 'Y': 3.61503}
	T	{('m', 'm'): 0.00799, ('m', 'i'): 4.83357, ('m', 'd'): None, ('i', 'm'): 0.61958, ('i', 'i'): 0.77255, ('d', 'm'): 0.0, ('d', 'd'): None}
106	M	{'A': 2.61238, 'C': 4.6652, 'D': 2.90035, 'E': 2.58371, 'F': 3.40111, 'G': 3.24748, 'H': 3.72403, 'I': 2.7102, 'K': 2.54322, 'L': 2.36402, 'M': 3.69264, 'N': 3.13736, 'P': 3.53515, 'Q': 3.009, 'R': 2.70022, 'S': 2.65142, 'T': 2.85255, 'V': 2.54643, 'W': 5.22806, 'Y': 3.67926}
	I	{'A': 2.68618, 'C': 4.42225, 'D': 2.77519, 'E': 2.73123, 'F': 3.46354, 'G': 2.40513, 'H': 3.72494, 'I': 3.29354, 'K': 2.67741, 'L': 2.69355, 'M': 4.2469, 'N': 2.90347, 'P': 2.73739, 'Q': 3.18146, 'R': 2.89801, 'S': 2.37887, 'T': 2.77519, 'V': 2.98518, 'W': 4.58477, 'Y': 3.61503}
	T	{('m', 'm'): 0.36202, ('m', 'i'): 5.18438, ('m', 'd'): 1.21023, ('i', 'm'): 0.61958, ('i', 'i'): 0.77255, ('d', 'm'): 0.0, ('d', 'd'): None}
```
The modified (or not) object could be writen to a file for further analysis. 
```python3 
hmmObj.file_format("hmm_folder/test.hmm")
```
### Search by hmmsearch and hmmerscan and automatisation
