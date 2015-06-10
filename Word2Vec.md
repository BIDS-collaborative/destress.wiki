#Overview
We are pursuing 2 approaches for our word2vec implementation. In both cases, we are following the general steps:

1. Convert word2vec model from .txt format to .fmat for BIDMach compatability 

2. Generate our Data Matrix (more info below)

3. Align indices of Data Matrix and word2vec Matrix (by aligning each with our MasterDictionary Matrix)

4. Multiply Transpose of Data Matrix with word2vec matrix (This is our "magic matrix")

5. Run Queries on the magic matrix

# Matrices:

### Master Dictionary

### Data Matrix

### Google News
We are simply using the provided word2vec model, that was trained on the Google News corpus:
https://code.google.com/p/word2vec/

### Live Journal

#Running the word2vec queries:
On Mercury, go to /home/gyoo/ and run the following:
   
##### Google News word2vec model :  
    $ bash queryGoogle.sh'
##### Live Journal word2vec model :  
    $ bash queryLJ.sh'

In both instances, wait for BIDMach to load, and at the scala interpreter, run:
    
    > query("sentence or word to query", X);

where X = the number of results desired.
