This list tracks the supported Interledger functionality in Quilt as compared to the reference implementation libraries found in the [InterledgerJS](https://github.com/interledgerjs/) project:

|Feature | Quilt (Java) | Javascript |
|:------:|:------------:|:----------:|
| Packets | | |
| | <ul><li>[x] [ILP Packets](https://github.com/hyperledger/quilt/tree/master/ilp-core/src/main/java/org/interledger/core)</li></ul>        | <ul><li>[x] BTP Packets</li></ul>     |
| | <ul><li>[x] [BTP Packets](https://github.com/hyperledger/quilt/tree/master/btp-core/src/main/java/org/interledger/btp)</li></ul>        | <ul><li>[x] BTP Packets</li></ul>     |
| OER Codecs | | |
| | <ul><li>[x] [ILP OER Codec](https://github.com/hyperledger/quilt/tree/master/ilp-core-codecs/src/main/java/org/interledger/core/asn)</li></ul>        | <ul><li>[x] ILP OER Codec</li></ul>     |
| | <ul><li>[x] [BTP OER Codec](https://github.com/hyperledger/quilt/tree/master/btp-core-codecs/src/main/java/org/interledger/btp/asn)</li></ul>        | <ul><li>[x] BTP OER Codec</li></ul>     |
| BTP Plugins | | |
| | <ul><li>[x] BTP Client Plugin</li></ul>        | <ul><li>[x] BTP Client Plugin</li></ul>     |
| | <ul><li>[ ] BTP Server Plugin</li></ul>        | <ul><li>[x] BTP Server Plugin</li></ul>     |

