*All commands are as if run from BIDMach root.*

1. Process raw xml using `./bin/xmltweet.exe` 
  - this currently generates a file in the same location as the input file which is problematic
  - this generates a sparse matrix of tokens
  - xmltweet.exe has specialized date, emoticon, and XML tag handling (need pointer to docs)

2. BIDMach proper (`./bidmach` or `./bidmach notebook`) can load and unify token dictionaries
  - then, we do basic sentiment analysis based on "ground truth" emotions for now