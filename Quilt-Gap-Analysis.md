This list tracks the supported Interledger functionality in Quilt as compared to the reference implementation libraries found in the [InterledgerJS](https://github.com/interledgerjs/) and [Interledger-rs](https://github.com/interledger-rs/interledger-rs) projects:

| **Group** | **Feature** | **Java** | **Javascript** | **Rust** |
|------:|:------:|:------------:|:----------:|:----:|
| **Packets** |
| | ILPv4 Packets  | ✅| ✅| ✅| ✅
| | BTP Packets    | ✅| ✅| ✅| ✅
| | IL-DCP Packets | ✅| ✅| ✅| ✅
| | STREAM Packets | ❌| ✅| ✅| ✅
| **Codecs** |
| | ILPv4 Codecs  | ✅| ✅| ✅| ✅
| | BTP Codecs    | ✅| ✅| ✅| ✅
| | IL-DCP Codecs | ✅| ✅| ✅| ✅
| | STREAM Codecs | ❌| ✅| ✅| ✅
| **Protocols** |
| | SPSP | ❌| ✅| ✅| ✅
| | STREAM | ❌| ✅| ✅| ✅
| **Nodes** |
| | Sender | ❌| ✅| ✅| ✅
| | Connector | ✅| ✅| ✅| ✅
| | Receiver | ❌| ✅| ✅| ✅
