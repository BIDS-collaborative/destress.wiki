*All commands are as if run from BIDMach root.*

1. Process raw xml using `/var/local/destress/scripts/xmltweet.exe` 
  - this generates a sparse matrix of tokens
  - xmltweet.exe has specialized date, emoticon, and XML tag handling (need pointer to docs)
  - Updated version allows the user to specify output directory of files
      - eg: `/path/to/parser/xmltweet.exe -i /path/infilename.xml -o /path/desired/xmlIMat/output/ -d /path/desired/dictionary/dictname`
      - Output: `infilename.xml.imat`, `dictname.imat`, `dictname.sbmat`

2. BIDMach proper (`./bidmach` or `./bidmach notebook`) can load and unify token dictionaries
  - then, we do basic sentiment analysis based on "ground truth" emotions for now