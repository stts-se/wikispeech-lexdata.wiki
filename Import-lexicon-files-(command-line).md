As of 2017-02-23, you should be able to import the following lexicon data:

<!--     $ cd $GOPATH/src/github.com/stts-se/pronlex -->

#### Swedish

    pronlex$ go run lexio/import/import.go lexserver/pronlex.db sv-se.nst ~/gitrepos/lexdata/sv-se/nst/swe030224NST.pron-ws.utf8.gz sv-se_ws-sampa 

#### Norwegian Bokmål

    pronlex$ go run lexio/import/import.go lexserver/pronlex.db nb-no.nst ~/gitrepos/lexdata/nb-no/nst/nor030224NST.pron-ws.utf8.gz nb-no_ws-sampa

#### US English

    pronlex$ go run lexio/import/import.go lexserver/pronlex.db en-us.cmu ~/gitrepos/lexdata/en-us/cmudict/cmudict-0.7b-ws.utf8 en-us_sampa_mary

<!--
github.com/stts-se/pronlex$ go run lexio/import/import.go pronlex.db sv-se.nst [LEX FILE FOLDER]/sv-se/nst/swe030224NST.pron-ws.utf8.gz sv-se_ws-sampa [SYMBOLSET FOLDER]
# [SYMBOLSET FOLDER] is used for validation upon import. skip if you don't want validation (it takes some extra time).
-->