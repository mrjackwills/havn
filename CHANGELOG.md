# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.12'>v0.3.12</a>
### 2026-12-14

### Chores
+ .devcontainer updated, [b1211a56](https://github.com/mrjackwills/havn/commit/b1211a56d08fa1a7db0562c6c67e71c645e2ade7)
+ dependencies updated, [044fa136](https://github.com/mrjackwills/havn/commit/044fa13688bb000d926145a24fabf661cca46901)

### Fixes
+ port_description lifetime, [a3174699](https://github.com/mrjackwills/havn/commit/a317469953bc5bd77415e96925941c0c2e810fa2)

### Refactors
+ use SocketAddr for TcpStream - rather than string, [2507c530](https://github.com/mrjackwills/havn/commit/2507c530c6a3b8f57e3ed99021100c406e5e6bbe)
+ remove unused derives, [f83e48cd](https://github.com/mrjackwills/havn/commit/f83e48cd100fc3be06846bfe73e92e0ffdf691e9)
+ scan_port loop, [9ad6addf](https://github.com/mrjackwills/havn/commit/9ad6addf5ceec92491e5db86d61ea606cf918a05)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.11'>v0.3.11</a>
### 2026-12-05

### Chores
+ .devcontainer updated, [31727c9a](https://github.com/mrjackwills/havn/commit/31727c9ae1926a2e2c7b303cce234b659f1b4c21)
+ Rust version updated, [6a165be3](https://github.com/mrjackwills/havn/commit/6a165be33277c2faccabb43bcf8602293774ce89), [1bf6f4da](https://github.com/mrjackwills/havn/commit/1bf6f4da16ecaecfa159a9139e5919e0135f4f38)
+ dependencies updated, [8abfd05b](https://github.com/mrjackwills/havn/commit/8abfd05bbf418454d9030aa237772754a649f2a3)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.10'>v0.3.10</a>
### 2026-10-02

### Chores
+ dependencies updated, [a8b3659a](https://github.com/mrjackwills/havn/commit/a8b3659a525e314d265275cc7ac7e68c3ea580c0)
+ Rust version bump, [c67525f9](https://github.com/mrjackwills/havn/commit/c67525f9a72d836c460d2ec442fe45027bc8b16b)

### Fixes
+ set minimum port number to 1, [be9591b3](https://github.com/mrjackwills/havn/commit/be9591b30f7154dc92f4b24a48018f05f968e12c)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.9'>v0.3.9</a>
### 2026-08-23

### Chores
+ Rust version bump to 1.91.1, [9b045508](https://github.com/mrjackwills/havn/commit/9b0455083d92101d3c1f9c1c6d818fc3165bebbe)
+ GitHub workflow updated, [46058e9a](https://github.com/mrjackwills/havn/commit/46058e9a73dd55a7ae1c95ca3abca23917c1cdcb)
+ dependencies updated, [8d5d86b4](https://github.com/mrjackwills/havn/commit/8d5d86b493ac96ac6fd739d3a4a133cd8a5f77a7), [34c1308d](https://github.com/mrjackwills/havn/commit/34c1308d906fe807ad2df02e18c89fd91e35134a)

### Features
+ use `futures::stream` instead of `tokio::spawn`, [4f94ed82](https://github.com/mrjackwills/havn/commit/4f94ed82eac32555c0f93b09f194d3d7189c1814)

### Fixes
+ use saturating arithmetic, [81ab40dd](https://github.com/mrjackwills/havn/commit/81ab40dddba476e12b60ff284e0715ab88159adf)
+ parse_arg check for 0 values, [9fe2b6dc](https://github.com/mrjackwills/havn/commit/9fe2b6dc1ab7348e0442a27cf5b81ff0953df4b2)
+ _typos.toml, [d8216adb](https://github.com/mrjackwills/havn/commit/d8216adb883e4f2cc168911383143816b6ed252d)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.8'>v0.3.8</a>
### 2026-07-15

### Chores
+ dependencies updated, [6d072511](https://github.com/mrjackwills/havn/commit/6d07251183236f194ea43029b527bf490615df1d), [44d1a056](https://github.com/mrjackwills/havn/commit/44d1a05600354a97eaa210d26c1b5fd5f84e93d9)
+ .devcontainer updated, [d9e54970](https://github.com/mrjackwills/havn/commit/d9e5497008dfaacbb2d2b09f58aa11531722aaec)

### Features
+ introduce `rust-version` minimum, future release will be kept 4 releases behind latest Rust version, [fe404fd3](https://github.com/mrjackwills/havn/commit/fe404fd334a9f0827885cfc3a35bff90586e72b3)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.7'>v0.3.7</a>
### 2026-04-27

### Fixes
+ GitHub workflow container build, [4a57e264](https://github.com/mrjackwills/havn/commit/4a57e264ce06c615ed75275bddf5ed1450d6b5df)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.6'>v0.3.6</a>
### 2026-04-24

### Chores
+ dependencies updated, [9ff5bb81](https://github.com/mrjackwills/havn/commit/9ff5bb81b01ecadf187776fd4d04b967dccef390)
+ Rust 1.95.0 linting, [1b1d5c54](https://github.com/mrjackwills/havn/commit/1b1d5c540a305c5d22178ce51130019fc7200cee)
+ GitHub workflow updated, [a30ad854](https://github.com/mrjackwills/havn/commit/a30ad8541a837200e3bac661214618986377d0bd)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.5'>v0.3.5</a>
### 2026-03-08

### Chores
+ GitHub workflow dependencies updated, [664817e7](https://github.com/mrjackwills/havn/commit/664817e73d91fc95f5d15df1326f2bd6f10599b1)
+ dependencies updated, [39105024](https://github.com/mrjackwills/havn/commit/39105024387f07caa089138c57f65908479e5b67)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.4'>v0.3.4</a>
### 2026-01-21

### Chores
+ GitHub workflow updated, [45b0753b](https://github.com/mrjackwills/havn/commit/45b0753b6b734f2f4574155cb96366a7786b5b5f)
+ dependencies updated, [87bc2a41](https://github.com/mrjackwills/havn/commit/87bc2a412f306916f77af471802a250ee44f9477)

### Fixes
+ Cargo.toml linting workaround, [7d293932](https://github.com/mrjackwills/havn/commit/7d2939322f1ba2ddfd97433d980d965f8a711bf6)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.3'>v0.3.3</a>
### 2025-11-18

### Chores
+ Rust 1.91 linting, [67f84acc](https://github.com/mrjackwills/havn/commit/67f84acc40a14ee97608eea40dedf4e18c748871)
+ dependencies updated, [97c292de](https://github.com/mrjackwills/havn/commit/97c292de48dcecb2824ee3d7de917e2e617c0eae)

### Features
+ use async_channel, [85d74325](https://github.com/mrjackwills/havn/commit/85d743251096ff431666865bcde6f3aa73b2ef8c)
+ Spawn in main, supposedly a performance improvement, [d7a06743](https://github.com/mrjackwills/havn/commit/d7a06743f5ca1f02f0010d34e29af240637598e2)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.2'>v0.3.2</a>
### 2025-09-24

### Docs
+ README.md updated, added x-cmd, closes [#9](https://github.com/mrjackwills/havn/issues/9), [938121c0](https://github.com/mrjackwills/havn/commit/938121c0dc359e1b3cae5783379aecb146225c5a)

### Fixes
+ Workflow package permissions, [f5937692](https://github.com/mrjackwills/havn/commit/f593769272b3c96e4aa6e2bcad9408bbc22eba45)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.1'>v0.3.1</a>
### 2025-09-24

### Chores
+ create_release.sh updated, [f0f142af](https://github.com/mrjackwills/havn/commit/f0f142af59f5dcad2d89460e7184885a08e9cedd), [844c8fd4](https://github.com/mrjackwills/havn/commit/844c8fd48ba86400ac6197e6fff70327cbb04f07)
+ _typos.toml updated, [2b5e50b4](https://github.com/mrjackwills/havn/commit/2b5e50b4c7c362f21c7ed5d4e78852dcdebd967a)
+ GitHub workflow update, [cb342075](https://github.com/mrjackwills/havn/commit/cb342075980319ef816f3e2df5af71734f003892), [7d1ed78d](https://github.com/mrjackwills/havn/commit/7d1ed78d213bda8a84eaa0d23153d9dc76ebce2c)
+ dependencies updated, [2ffc8ea7](https://github.com/mrjackwills/havn/commit/2ffc8ea743ccf5dbca5664c9b3ec092d8d3812e9)

### Features
+ Hide spinner when in verbose mode, [a4ac2725](https://github.com/mrjackwills/havn/commit/a4ac2725f8d6581290a7e83219652f252e7cde69)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.3.0'>v0.3.0</a>
### 2025-08-12

### Chores
+ Rust 1.87.0 linting, [c5aaca91](https://github.com/mrjackwills/havn/commit/c5aaca91df7ba130fd192bff2e754d5f3c486c96)
+ dependencies updated, [92a43279](https://github.com/mrjackwills/havn/commit/92a43279286d2807e8ca65241997317f229f0b70), [70c9be4e](https://github.com/mrjackwills/havn/commit/70c9be4e847aae50efd0770b13831956eb5424f1)
+ devcontainer updated, [8bb58c94](https://github.com/mrjackwills/havn/commit/8bb58c94ff1c669df8dc77202b2c9b3eb4519a4c)
+ create_release.sh updated, [5dccbe4f](https://github.com/mrjackwills/havn/commit/5dccbe4f419a81aaf214e006b2fd3b23a3c99e66)

### Features
+ verbose mode with `--verbose` cli argument, [e3c58e6e](https://github.com/mrjackwills/havn/commit/e3c58e6e70c1c94c76d2fea05503ef5e13c73c42)

### Refactors
+ Dockerfile dead code removed, [4f145d68](https://github.com/mrjackwills/havn/commit/4f145d68d125dba6ed3ee636e48bfbad0a60b2dd)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.2.1'>v0.2.1</a>
### 2025-04-06

### Chores
+ dependencies updated, [703293f8](https://github.com/mrjackwills/havn/commit/703293f87f34df193b10e253b4e319bd672b85f9)
+ Rust 1.86.0 linting, [2754275c](https://github.com/mrjackwills/havn/commit/2754275cd7a9ce2d8a8040fe463d4fc87e8ec49b)

### Refactors
+ create_release.sh, [cb887a45](https://github.com/mrjackwills/havn/commit/cb887a45608519c848d9bb5daa900d1a8aa25d48)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.2.0'>v0.2.0</a>
### 2025-02-24

### Chores
+ create_release.sh updated, [3ace9282](https://github.com/mrjackwills/havn/commit/3ace928230f00ff3d7cfe00a11056238a30b180b), [c80530b7](https://github.com/mrjackwills/havn/commit/c80530b7cacf5717efffc554a8c23cc9f7ff1252)
+ dependencies updated, [baffbc6f](https://github.com/mrjackwills/havn/commit/baffbc6f53f36e7c1cc1f31628859b5788dc6181)
+ .devcontainer updated, [87a2ff5a](https://github.com/mrjackwills/havn/commit/87a2ff5ad72d67f05fa9c9ad4c499587f448a093)

### Features
+ update to Rust 2024 edition, [e98f1a40](https://github.com/mrjackwills/havn/commit/e98f1a40af3ce3894cd590b4f32facb9ccba5f59)
+ GitHub workflow updated, [c0ce8721](https://github.com/mrjackwills/havn/commit/c0ce87218a851a7bd24eb450e482b7cab4c3b667)

### Refactors
+ dead code removed, [05fceb33](https://github.com/mrjackwills/havn/commit/05fceb33ef8a2e7bf77c8230dd3e5774adc71d9b)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.18'>v0.1.18</a>
### 2025-01-13

### Chores
+ dependencies updated, [f7f92e41](https://github.com/mrjackwills/havn/commit/f7f92e413057502470e691187382ec903cb62f5e), [abde533c](https://github.com/mrjackwills/havn/commit/abde533c224eb898eb8c3b51dc3c7daa0b0cd4db)
+ Rust 1.84 linting, [db9773cc](https://github.com/mrjackwills/havn/commit/db9773cc6253a4f1b6293d3c5c2db4bedb66d5c8)
+ add `havn` to `_typos.toml`, [acd2b6f4](https://github.com/mrjackwills/havn/commit/acd2b6f4022549bca874fe65250324fdd363596e)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.17'>v0.1.17</a>
### 2024-12-03

### Chores
+ dependencies updated, [7d3ba6d9](https://github.com/mrjackwills/havn/commit/7d3ba6d9e0716117ef87e239b6b54e4459cfab75), [fdbee8b9](https://github.com/mrjackwills/havn/commit/fdbee8b900cbd7c97525bb91668eb695f288808f)

### Features
+ use a `Vec<u16>` for ports, and pop from back, [167314a1](https://github.com/mrjackwills/havn/commit/167314a1db209c501abf232de2de47b342fa10ec)

### Fixes
+ Dockerfile build `$BUILDPLATFORM`, [b7f671f9](https://github.com/mrjackwills/havn/commit/b7f671f9ea4ed30a9b7f55ecfcc01203ac1710a5), [1fa363b2](https://github.com/mrjackwills/havn/commit/1fa363b27c8d943326c5c88318b4a8142dedaaaa)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.16'>v0.1.16</a>
### 2024-10-20

### Fixes
+ Set default address to `::1` when using IPv6 with no user provided address, [99a5a828](https://github.com/mrjackwills/havn/commit/99a5a82881d302c004f654ea6d431c6bc6cbc727)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.15'>v0.1.15</a>
### 2024-10-20

### Chores
+ dependencies updated, [6f40bc5c](https://github.com/mrjackwills/havn/commit/6f40bc5c388be9b29509ebd6f87deb102b3cde21)
+ create_release.sh updated, [a41076bb](https://github.com/mrjackwills/havn/commit/a41076bbdb2b66ef959ec448f59a418414924b40)
+ .devcontainer updated, [7762396b](https://github.com/mrjackwills/havn/commit/7762396b071940cda2e4f26a1915793a2e5e706c)

### Refactors
+ dead code removed, [d55ae88f](https://github.com/mrjackwills/havn/commit/d55ae88febc3f672732928b58b115e0686e6ce8a)

### Tests
+ scan over localhost on ipv6, [a3abe774](https://github.com/mrjackwills/havn/commit/a3abe7740b83a82d0070dc525d973c3ad8ada86f)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.14'>v0.1.14</a>
### 2024-09-06

### Chores
+ Rust 1.81 linting, [466fd826](https://github.com/mrjackwills/havn/commit/466fd8263cd0b4c2fc2c41d71e706b0984e1f4ce)
+ dependencies updated, [8d5490c8](https://github.com/mrjackwills/havn/commit/8d5490c8220244326dc653a807615dcc562eab00)

### Docs
+ README.md aarch64 cross build typo, [69df36ba](https://github.com/mrjackwills/havn/commit/69df36bad2a284d989c7d232ee6558121931fe2a)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.13'>v0.1.13</a>
### 2024-07-25

### Chores
+ .devcontainer updated, [d79cbe37](https://github.com/mrjackwills/havn/commit/d79cbe37053dc1f41ca843e64e75612a369e9978)
+ dependencies updated, [1809faa9](https://github.com/mrjackwills/havn/commit/1809faa95e28daf61330b72333fd97a03a721002)

### Fixes
+ install.sh use curl, [ba6218c7](https://github.com/mrjackwills/havn/commit/ba6218c7b365bfbf1ce025088e8e26caac017290)
+ dockerfile lowercase stages, [98e5f722](https://github.com/mrjackwills/havn/commit/98e5f72227038d8b5927d458fe524c6d27e21fc2)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.12'>v0.1.12</a>
### 2024-06-17

### Chores
+ dependencies updated, [eb48e49f](https://github.com/mrjackwills/havn/commit/eb48e49f4efe059fc163b3867d5410cd191f90b6)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.11'>v0.1.11</a>
### 2024-05-06

### Chores
+ dependencies updated, [7c396072](https://github.com/mrjackwills/havn/commit/7c39607227690f91090d2beeb6eee62b53fbb43d), [81f1b9e6](https://github.com/mrjackwills/havn/commit/81f1b9e6fb5998e02a5ebc8904bf5bb5d2ca5ffb), [af2c9d22](https://github.com/mrjackwills/havn/commit/af2c9d226925b2571620d0306b72e80764a96ea4)
+ Rust 1.78.0 linting, [ed6b20f6](https://github.com/mrjackwills/havn/commit/ed6b20f6a0284dd7c0cc858acff14bda5a15a31a)

### Fixes
+ Fix `arch` command not found, thanks [Chleba](https://github.com/Chleba), [b4d4c2b5](https://github.com/mrjackwills/havn/commit/b4d4c2b51d8c492be97d7aa02d84e323acdc8a69)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.10'>v0.1.10</a>
### 2024-04-15

### Chores
+ Dependencies updated, [bec41d4b](https://github.com/mrjackwills/havn/commit/bec41d4b8f176b0f99ec74dcba57aef80f458d9a), [86254c49](https://github.com/mrjackwills/havn/commit/86254c4924e78b621cfe5b2d716d692daa455dd0)

### Docs
+ add arch linux instructions, thanks [orhun](https://github.com/orhun), [c5d49803](https://github.com/mrjackwills/havn/commit/c5d49803deb415189c38ce9fe29e93501a4f5cf6)

### Fixes
+ `get_extra_ips()` errant comma addition removed, [dcb05f1c](https://github.com/mrjackwills/havn/commit/dcb05f1c623ba26c151c6f2b79a02b9559f9b2cb)

### Refactors
+ Refactor main fn to use let-else, thanks [Thorsten Hans](https://github.com/ThorstenHans), [4f0b5b3b](https://github.com/mrjackwills/havn/commit/4f0b5b3b4ff199cb84566c9cb082a81bca797359)
+ only match in the fmt::Display impl's when not in MONOCHROME mode, [11a5abe5](https://github.com/mrjackwills/havn/commit/11a5abe5b9e3650918d5dac927d37f697c5443e7)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.9'>v0.1.9</a>
### 2024-03-31

### Chores
+ dependencies updated, [36a918b1](https://github.com/mrjackwills/havn/commit/36a918b150098da934348f3526aee754d4d7ad17), [bdd368f9](https://github.com/mrjackwills/havn/commit/bdd368f9dd62df8a98bff78d753749bae3a54c2e)
+ GitHub workflow dependency updated, [10978f92](https://github.com/mrjackwills/havn/commit/10978f926352348b6f110ac64df9b2713536315a)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.8'>v0.1.8</a>
### 2024-02-12

### Chores
+ .devcontainer updated, [04f23e5e](https://github.com/mrjackwills/havn/commit/04f23e5e3d87334ccf210097e7c0f6abf0d635eb)
+ create_release v0.5.4, [6cbd5114](https://github.com/mrjackwills/havn/commit/6cbd51145a4a108ed98e178a573c990ee1bae118), [fae25ff6](https://github.com/mrjackwills/havn/commit/fae25ff6520c1125dfcec0e5c32f6fa63f438b50)
+ GitHub workflow action dependency bump, [ee2eeb6b](https://github.com/mrjackwills/havn/commit/ee2eeb6bdc7f8187e1522f4dcf5f62830fab0c9b)
+ dependencies updated, [644ed7e9](https://github.com/mrjackwills/havn/commit/644ed7e9632d408cd96f1e7b7f085d46b57aa836), [6242b3ce](https://github.com/mrjackwills/havn/commit/6242b3ce622d1de340341f3dcd2acb586370d93a), [fb2db506](https://github.com/mrjackwills/havn/commit/fb2db50695f38656c37f1b816c0c5db695c0d236)
+ files formatted, [6b6b8335](https://github.com/mrjackwills/havn/commit/6b6b83351bb8dbacf8fce1adeb0404ae743d9852)

### Fixes
+ .gitattributes, [a445136e](https://github.com/mrjackwills/havn/commit/a445136e086b42b7973ff7951b78d9826741e995)

### Refactors
+ text_color map removed, [d1b36d31](https://github.com/mrjackwills/havn/commit/d1b36d31f09407776efcf4dce415a3ab293e8e8f)
+ GitHub action workflow improved, [1c4f7a2c](https://github.com/mrjackwills/havn/commit/1c4f7a2c31b20e61e3109abc975116e5b05b5a74)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.7'>v0.1.7</a>
### 2023-12-30

### Chores
+ .devcontainer updated, [eb887f4b](https://github.com/mrjackwills/havn/commit/eb887f4b0344919c24be2136f874f3eb5bebeaa6)
+ dependencies updated, [4b049b59](https://github.com/mrjackwills/havn/commit/4b049b59f1fab35ffdd6c360ce4a6337bf5f55ae)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.6'>v0.1.6</a>
### 2023-11-17

### Chores
+ lints moved to Cargo.toml, [4e397e10](https://github.com/mrjackwills/havn/commit/4e397e107355f41631b893a367e6a9cc5c9a87c4)
+ .devcontainer updated, [f2ca3bc1](https://github.com/mrjackwills/havn/commit/f2ca3bc12a4bed2ea43af3ecf052a4cdb5478427)
+ dependencies updated, [b10346bf](https://github.com/mrjackwills/havn/commit/b10346bfb13452ec104985d632963c0df9bab818), [7a841f81](https://github.com/mrjackwills/havn/commit/7a841f81dca151a1a23b0d8fe0c37878b5664c19)
+ devcontainer plugin updated, [21e58543](https://github.com/mrjackwills/havn/commit/21e58543767b9d15de3b8bdcad04ff88466e8d0f)

### Refactors
+ GitHub workflow use matrix concurrency, [2767aae0](https://github.com/mrjackwills/havn/commit/2767aae04df7dc09fa8b09d7da209759761b5fb3)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.5'>v0.1.5</a>
### 2023-10-09

### Chores
+ dependencies updated, [d61cf8d2](https://github.com/mrjackwills/havn/commit/d61cf8d2e8056b13b6de9d8a664495906296cfac), [077fd74d](https://github.com/mrjackwills/havn/commit/077fd74db2cb9609ae298c0178c2d5985e4945ee), [2f3829fc](https://github.com/mrjackwills/havn/commit/2f3829fc7fca5a9f31db56241d9ef0913c121297) 

### Refactors
+ Spinner fn new, use an atomic swap for spinner.start(), [9a0faa12](https://github.com/mrjackwills/havn/commit/9a0faa129f34da32823178689448a1a9eebd042a)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.4'>v0.1.4</a>
### 2023-08-25

### Chores
+ dependencies updated, [ac14f79c](https://github.com/mrjackwills/havn/commit/ac14f79ccedd6f35967ecc41b5ea7ce3e9066d17), [c3f526d3](https://github.com/mrjackwills/havn/commit/c3f526d37d95534ae736a76aa279193bca6c1707)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.3'>v0.1.3</a>
### 2023-07-30

### Chores
+ dependencies updated, [67c64d28](https://github.com/mrjackwills/havn/commit/67c64d28ab728614b85fa8a3f93a270e226da4e2)
+ create_release v0.3.0, [594a901e](https://github.com/mrjackwills/havn/commit/594a901e374a155736f6f755aa5d71b9ecfbc5fe)

### Docs
+ readme updated, [43f23a47](https://github.com/mrjackwills/havn/commit/43f23a4780d102a2af20d3c1e0846509389484f5)

### Features
+ monochrome mode, closes [#1](https://github.com/mrjackwills/havn/issues/1), [1efd3905](https://github.com/mrjackwills/havn/commit/1efd39050fa4471d773d5a84607514952e9079d9)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.2'>v0.1.2</a>
### 2023-06-04

### Chores
+ dependencies updated, [26d4197f](https://github.com/mrjackwills/havn/commit/26d4197f4cf64e05a4973f57e53d603d4da72535), [8a3ea4e8](https://github.com/mrjackwills/havn/commit/8a3ea4e86c99e3d282723ea339335f2f81936d1f), [2e693022](https://github.com/mrjackwills/havn/commit/2e69302289315cf87adeb142c3737da7e347c897)

### Docs
+ readme updated, [b2ae7a40](https://github.com/mrjackwills/havn/commit/b2ae7a40a7796e060ac7d4d7838bc60a445d50ff)
+ cli arguments description updated, [bed82a62](https://github.com/mrjackwills/havn/commit/bed82a62e45b913001dbf358f463f01f79c7503e)

### Refactors
+ spinner, frames into a const, [43328651](https://github.com/mrjackwills/havn/commit/4332865178fa8d78d5f2c0b95adb5e40622301ea)

### Reverts
+ .devcontainer sparse protocol env removed, behaviour is now default in Rust 1.70, [2ecf56a4](https://github.com/mrjackwills/havn/commit/2ecf56a4f233423230e8f661068e7429634e0165)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.1'>v0.1.1</a>
### 2023-05-21

### Chores
+ dependencies updated, [a17b140c](https://github.com/mrjackwills/havn/commit/a17b140c4cab583b9471f271a429a98f981fba2c)

### Docs
+ README.md tweaked, [094b5ff5](https://github.com/mrjackwills/havn/commit/094b5ff5b3698ba8210bfcb47e11eb70e3613937), [bad851fd](https://github.com/mrjackwills/havn/commit/bad851fd32f21a18c46dfc88ec00698f9ee61607)
+ readme webp added, [df35213d](https://github.com/mrjackwills/havn/commit/df35213d5f44ed14e79e3ad3ecbd54a3e94d3740)
+ comment improved, [bd207421](https://github.com/mrjackwills/havn/commit/bd20742199411511f98383cc63d77e6ac742183b)

### Fixes
+ cli_arg descriptions improved, [78e0e865](https://github.com/mrjackwills/havn/commit/78e0e86522ae51313e336a5ff9b6763d1a08c48d)

### Refactors
+ spinner use [char;10] instead of enum, [8d38f25d](https://github.com/mrjackwills/havn/commit/8d38f25d7a7fdd4df08bc5ec6f817bbf61da421b)
+ color enum just store digit, add escape chars in `write!()`, [517f422f](https://github.com/mrjackwills/havn/commit/517f422fc5252719b4006e3ef44852f5de666c3a)

### Tests
+ refactor parse_arg tests, [cd6c27b9](https://github.com/mrjackwills/havn/commit/cd6c27b9cb0a077d33afc866a6c2d2295070027b)

# <a href='https://github.com/mrjackwills/havn/releases/tag/v0.1.0'>v0.1.0</a>
### 2023-05-18

### Features
+ init commit
