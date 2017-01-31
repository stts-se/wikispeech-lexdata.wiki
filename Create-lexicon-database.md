# Create db and start server

## Preparation steps

1. Set up go and source code

     1. Install go following instructions here: https://golang.org/dl/ (source code tested with go1.7.4 as of 2017-01-31)

     2. Check out source code

    `$ mkdir -p ~/go/src/github.com/stts-se`

    `$ cd ~/go/src/github.com/stts-se`

    `stts-se$ git clone git@github.com:stts-se/pronlex.git`

 

2. Fetch the following repositories using `git clone`:
    
     `$ mkdir -p ~/gitrepos`

     `$ cd ~/gitrepos`

     `gitrepos$ git clone git@github.com:stts-se/lexdata.git`


3. Prepare symbol set files
    
     `gitrepos$ cd pronlex/lexserver`

     `lexserver$ mkdir symbol_set_file_area`

     `lexserver$ cp ~/gitrepos/lexdata/*/*/*.tab symbol_set_file_area`

4. Create an empty database
    
  `$ cd ~/gitrepos/pronlex`
  
  `pronlex$ go run dbapi/createEmptyDB/createEmptyDB.go lexserver/pronlex.db`

## Import lexicon files

1. Swedish

    `pronlex$ go run lexio/import/import.go lexserver/pronlex.db sv-se.nst ~/gitrepos/lexdata/sv-se/nst/swe030224NST.pron-ws.utf8.gz sv-se_ws-sampa `

2. Norwegian

    `pronlex$ go run lexio/import/import.go lexserver/pronlex.db nb-no.nst ~/gitrepos/lexdata/nb-no/nst/nor030224NST.pron-ws.utf8.gz nb-no_ws-sampa`

3. US English

    `pronlex$ go run lexio/import/import.go lexserver/pronlex.db en-us.cmu ~/gitrepos/lexdata/en-us/cmudict/cmudict-0.7b-ws.utf8 en-us_sampa_mary`


## Start the lexicon server

    pronlex$ cd lexserver
    lexserver$ go run *.go


