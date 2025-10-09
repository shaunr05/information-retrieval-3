# Changes to requirements.txt

Commented out regex requirement cause it lacks the prebuilt C++ wheel and installing MS C++ build tools as suggested took more than an hour just to finish 40 of the 343 packages.
Install regex as normal using
```bash
pip install regex
```
and then install dependencies using the requirements.txt file with pip.

# Using different comparison operators for searching

To use the different comparison methods, pass a string to the parameter `comparison=` in the `.search` function call.
Example:
```
inv_ind.search('{QUERY_HERE}', comparison="euclidean")
```

If no string is passed to this parameter, the default comparison method used is the Cosine similarity.
Below is a list of the available comparison methods:
1. cosine
2. euclidean
3. pearson
4. spearman
5. manhattan