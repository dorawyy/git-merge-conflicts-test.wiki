Ref: [Home page](https://travistorrent.testroots.org)

## Overview
TravisTorrent, a GHTorrent partner project, provides free and easy-to-use Travis CI build analyses to the masses through its open database.

We access the __Travis CI API__ and for each build, combine vanilla API data (such as build number and build result), with an analysis of the build log (such as how many tests were run, which test failed, …) and repository and commit data from GitHub (such as latency between pushing and building), acquired through __[GHTorrent](http://ghtorrent.org)__(offline mirror of data offered via Github REST API).

## Related Tools
[Tools used to create the data on TravisTorrent](https://github.com/TestRoots/travistorrent-tools) (written in ruby)
* Travis Poker: check whether a project has a Travis build history
* Travis Harvester: download Travis build logs
* Travis BuildLog Analyzer
* Build Metadata Extractor