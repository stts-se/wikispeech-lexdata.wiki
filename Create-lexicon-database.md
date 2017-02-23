## Preparation steps

1. Set up `go` and sqlite3

     1. Install `go` following the instructions here: https://golang.org/dl/ (source code tested with go1.7.4 as of 2017-01-31)

     2. Set your `$GOPATH` (we suggest `~/go`). Make sure `$GOPATH/bin` is in `$PATH`.

     3. Install [Sqlite3](https://www.sqlite.org/)

2. Clone the source code

    `$ mkdir -p $GOPATH/src/github.com/stts-se`  
    `$ cd $GOPATH/src/github.com/stts-se`  
    `stts-se$ git clone git@github.com:stts-se/pronlex.git`  

 
3. Clone the lexdata repository:
    
     `$ mkdir -p ~/gitrepos`  
     `$ cd ~/gitrepos`  
     `gitrepos$ git clone git@github.com:stts-se/lexdata.git`


4. Prepare symbol set files
    
     `gitrepos$ cd pronlex/lexserver`  
     `lexserver$ mkdir symbol_set_file_area`  
     `lexserver$ cp ~/gitrepos/lexdata/*/*/*.tab symbol_set_file_area`

4. Create an empty database
    
  `$ cd $GOPATH/src/github.com/stts-se/pronlex`  
  `pronlex$ go run dbapi/createEmptyDB/createEmptyDB.go lexserver/pronlex.db`  

<!--
## Import lexicon files

1. Swedish

    `pronlex$ go run lexio/import/import.go lexserver/pronlex.db sv-se.nst ~/gitrepos/lexdata/sv-se/nst/swe030224NST.pron-ws.utf8.gz sv-se_ws-sampa `

2. Norwegian

    `pronlex$ go run lexio/import/import.go lexserver/pronlex.db nb-no.nst ~/gitrepos/lexdata/nb-no/nst/nor030224NST.pron-ws.utf8.gz nb-no_ws-sampa`

3. US English

    `pronlex$ go run lexio/import/import.go lexserver/pronlex.db en-us.cmu ~/gitrepos/lexdata/en-us/cmudict/cmudict-0.7b-ws.utf8 en-us_sampa_mary`
-->

## Start the lexicon server

    pronlex$ cd lexserver
    lexserver$ go run *.go


## Import lexicon files

Use your browser to visit [localhost:8787/admin/lex_import](http://localhost:8787/admin/lex_import)  

As of 2017-02-23, you should be able to import the following lexicon data:

#### Swedish  
Lexicon name: sv-se.nst  
Symbol set: sv-se_ws-sampa  
Lexicon file:~/gitrepos/lexdata/sv-se/nst/swe030224NST.pron-ws.utf8.gz  

#### Norwegian Bokmål  
Lexicon name: nb-no.nst  
Symbol set: nb-no_ws-sampa  
Lexicon file:~/gitrepos/lexdata/nb-no/nst/nor030224NST.pron-ws.utf8.gz  

#### US English  
Lexicon name: en-us.cmu  
Symbol set: en-us_sampa_mary  
Lexicon file:~/gitrepos/lexdata/en-us/cmudict/cmudict-0.7b-ws.utf8  
