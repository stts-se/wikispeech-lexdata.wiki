## Lexicon data for Wikispeech

Steps taken to generate lexicon resources in this repository.

All lexicon resources here are based on publicly available resources.

N.B. Update 2017-02-17: new line format! If you update the pronlex git, you also need to download the new lexicon files from here and generate a new pronlex db.

### CMU dict
US English lexicon downloaded 2016-09-23

http://www.speech.cs.cmu.edu/cgi-bin/cmudict

 1. Downloaded lexicon file `cmudict-0.7b`
 2. Converted `cmudict-0.7b` to `cmudict-0.7b.utf8` using the following command (or similar):
    
    `$ iconv -f LATIN1 -t UTF-8 cmudict-0.7b > cmudict-0.7b.utf8`

 3. Converted file to Wikispeech format (incl syllable boundaries) using `go` package `pronlex/cmd/lexio/convert/CMU2WS`:

    `$ go run CMU2WS.go cmudict-0.7b.utf8 en-us_cmu.sym en-us_ws-sampa.sym enu_cmu_syll.g2p > cmudict-0.7b-ws.utf8`

 4. Uploaded `cmudict-0.7b-ws.utf8` to git: `lexdata/en-us/cmudict/` 2017-05-09

Update 2017-02-17: new line format  
Update 2017-05-09: new mapper file (ws-sampa) and corrected mapping for secondary stress  
Update 2017-05-11: updated filter for stress placement, and added syllable boundaries  

N.B.! The g2p file above is found in the new git repos rb2gp: https://github.com/stts-se/rbg2p/blob/master/server/g2p_files/enu_cmu_syll.g2p

### NST Swedish
NST Swedish pronunciation lexicon downloaded 2016-08-23

http://www.nb.no/sprakbanken/show?serial=oai%3Anb.no%3Asbr-22&lang=nb

 1. Downloaded file: http://www.nb.no/sbfil/leksikalske_databaser/leksikon/sv.leksikon.tar.gz

 2. Unpacked file:

  `$ tar xzvf sv.leksikon.tar.gz`

 3. Converted `swe030224NST.pron` to `swe030224NST.pron.utf8` using the following command (or similar):
    
    `$ cd 'NST svensk leksikon/swe030224NST.pron`

    `$ iconv -f LATIN1 -t UTF-8 swe030224NST.pron > swe030224NST.pron.utf8`

 4. Converted file to Wikispeech format using `go` package `pronlex/cmd/lexio/convert/svSeNST2WS`:

    `$ go run svSeNST2WS.go swe030224NST.pron.utf8 sv-se_nst-xsampa.sym sv-se_ws-sampa.sym > swe030224NST.pron-ws.utf8`

    (unparsable lines will be printed to stderr and discarded)

 5. Gzipped and uploaded `swe030224NST.pron-ws.utf8.gz` to git: `lexdata/sv-se/nst` 2017-02-17

Update 2016-10-28: added r-colored vowels   
Update 2017-02-17: new line format   
Update 2017-05-29: small update (moved one instance of secondary stress)   
Update 2017-09-26: removed some roman numerals ("C" transcribed like "100", "VI" as "6", etc)   
Update 2017-09-26: removed lines with GARB tags   


### NST Norwegian Bokmål
NST Norwegian Bokmål pronunciation lexicon downloaded 2016-08-25

http://www.nb.no/sprakbanken/show?serial=oai%3Anb.no%3Asbr-23&lang=nb

 1. Downloaded file: http://www.nb.no/sbfil/leksikalske_databaser/leksikon/no.leksikon.tar.gz

 2. Unpacked file:

  `$ tar xzvf no.leksikon.tar.gz`

 3. Converted `nor030224NST.pron` to `nor030224NST.pron.utf8` using the following command (or similar):
    
    `$ cd 'NSTs norske leksikon/nor030224NST.pron/`

    `$ iconv -f LATIN1 -t UTF-8 nor030224NST.pron > nor030224NST.pron.utf8`

 4. Converted file to Wikispeech format using `go` package `pronlex/cmd/lexio/convert/nbNoNST2WS`:

    `$ go run nbNoNST2WS.go nor030224NST.pron.utf8 nb-no_nst-xsampa.sym nb-no_ws-sampa.sym  >| nor030224NST.pron-ws.utf8`

    (unparsable lines will be printed to stderr and discarded)

 5. Gzipped and uploaded `nor030224NST.pron-ws.utf8.gz` to git: `lexdata/nb-no/nst` 2017-02-17

Update 2017-02-17: new line format   
Update 2017-05-29: small update (changed stress placement)   
Update 2017-09-26: removed lines with GARB tags   

---

Dependency: https://github.com/stts-se/pronlex