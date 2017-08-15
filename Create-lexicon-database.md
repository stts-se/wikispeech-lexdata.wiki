## I. Preparation steps

1. Prerequisites

     If you're on Linux, you may need to install `gcc` and `build-essential` for the `sqlite3` go adapter to work properly (the adapter is installed in _Download dependencies_ below):   
     `$ sudo apt-get install gcc`   
     `$ sudo apt-get install build-essential`

2. Set up `go` and sqlite3

     1. Install `go` following the instructions here: https://golang.org/dl/ (source code tested with go 1.8 as of 2017-03-28, but for now, 1.7 is also supported, although we will probably require 1.8 in the near future)

     2. Set your `$GOPATH` (we suggest `~/go`). Make sure the go binaries are in your `$PATH`.  
        If you're on Linux, add `export PATH=$PATH:/usr/local/go/bin` to your `.bashrc` file.  
        (if you installed `go` here: `/usr/local/go`)

     3. Install [Sqlite3](https://www.sqlite.org/)

3. Clone the source code

    `$ mkdir -p $GOPATH/src/github.com/stts-se`  
    `$ cd $GOPATH/src/github.com/stts-se`  
    `stts-se$ git clone https://github.com/stts-se/pronlex.git`  

4. Download dependencies
    
    `$ cd $GOPATH/src/github.com/stts-se/pronlex`   

    `pronlex$ go get ./...`   
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  or, if you want to know what's going on:    
    `pronlex$ go get -v ./...`

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Please note that the verbosity flag may give you a few confusing warnings, but you will at least see what packages are being processed.

5. Clone the lexdata repository:
    
     `$ mkdir -p ~/gitrepos`  
     `$ cd ~/gitrepos`  
     `gitrepos$ git clone https://github.com/stts-se/lexdata.git`


6. Prepare symbol sets and symbol set mappers/converters
    
     `$ cd $GOPATH/src/github.com/stts-se/pronlex/lexserver`  
     `lexserver$ mkdir symbol_set_file_area`  
     `lexserver$ cp ~/gitrepos/lexdata/*/*/*.tab symbol_set_file_area`   
     `lexserver$ cp ~/gitrepos/lexdata/mappers.txt symbol_set_file_area`  
     `lexserver$ cp -r ~/gitrepos/lexdata/converters/*.cnv symbol_set_file_area`  

The last command is optional, it copies pre-defined mapper definitions and tests.

7. Create an empty database
    
      `$ cd $GOPATH/src/github.com/stts-se/pronlex`  
      `pronlex$ mkdir lexserver/db_files`  
      `pronlex$ go run cmd/lexio/createEmptyDB/createEmptyDB.go lexserver/db_files/pronlex.db`  

## II. [Import lexicon files (command line)](https://github.com/stts-se/lexdata/wiki/Import-lexicon-files-(command-line))

Follow the instructions here if you want to import the lexicon files from the command line.

## III. Start the lexicon server

    pronlex$ cd lexserver
    lexserver$ go run *.go

## IV. [Import lexicon files (via browser)](https://github.com/stts-se/lexdata/wiki/Import-lexicon-files-(via-browser))

Follow the instructions here if you want to import the lexicon files via your browser.