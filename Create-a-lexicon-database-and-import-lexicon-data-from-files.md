# Create db and start server

## Preparation steps

1. Fetch the following repositories using `git clone`:
    
     ~$ mkdir -p gitrepos
     ~$ cd gitrepos
     gitrepos$ git clone git@github.com:stts-se/pronlex.git (source code)
     gitrepos$ git clone git@github.com:stts-se/lexdata.git (lexicon resources -- this repository)

2. Prepare symbol set files
    
     gitrepos$ cd pronlex/lexserver
     lexserver$ mkdir symbol_set_file_area
     lexserver$ cp ~/gitrepos/lexdata/*/*/*.tab symbol_set_file_area

3. Create an empty database
    
    $ cd ~/gitrepos/pronlex
    pronlex$ go run dbapi/createEmptyDB/createEmptyDB.go lexserver/pronlex.db

## Import lexicon files

1. Swedish

    pronlex$ go run lexio/import/import.go lexserver/pronlex.db sv-se.nst ~/gitrepos/lexdata/sv-se/nst/swe030224NST.pron-ws.utf8.gz sv-se_ws-sampa 

## Start the lexicon server

    pronlex$ cd lexserver
    lexserver$ go run *.go


