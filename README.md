# Changes to requirements.txt

Commented out regex requirement cause it lacks the prebuilt C++ wheel and installing MS C++ build tools as suggested took more than an hour just to finish 40 of the 343 packages.
Install regex as normal using
```bash
pip install regex
```
and then install dependencies using the requirements.txt file with pip.