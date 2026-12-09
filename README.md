# Rust Bee

## Introduction

The topic of build scripts will never end. 
I did one for Java called [7Bee](https://github.com/drogatkin/7Bee). Then I started using it for building Rust projects too.
Soon, I decided to rewrite it in Rust. Major disadvantage of 7Bee was using XML that made all scipts too bulky.
So one of the goals of the  **Rust Bee** was getting rid of XML, reducing the scripts footprint and making them easy readable.

## Rust Bee scripting language
The language is described [here](./doc/RUSTBEE.md).

## Bulding

It's a self building tool, however it needs a bootstrapping. [7Bee](https://github.com/drogatkin/7Bee) is used for the
[purpose](./bee-rust.xml) (see instructions inside).
You can use **RustBee** itself for building it after you built the starter version. 

The RustBee [script](./bee.7b) has one dependency [SimScript](https://github.com/vernisaz/simscript).
Clone it first at the same directory level as `rust_bee`. You can use the **install** target of the script for installing the tool.

### Dependencies
The following crates will be required to build the **RustBee**
- [SimTime](https://github.com/vernisaz/simtime)
- [SimZip](https://github.com/vernisaz/simple_rust_zip)
- [SimColor](https://github.com/vernisaz/simcolor)

Their repositories need to be checked out before building the **RustBee**.

and
- [Common shared modules](https://github.com/vernisaz/simincmod) (the repository should be just checked out on Windows)

if the HTTP GET is enabled, then the following crates need to be built prior:
- [unicase](https://github.com/seanmonstar/unicase)
- [http_req](https://github.com/jayjamesjay/http_req)

If RustBee used for building them, then the build scripts are:
```
# from https://github.com/jayjamesjay/http_req# from https://github.com/jayjamesjay/http_req
# the repository location - workspace/side/http_req
crate  =http_req
crate main=lib
crate_src=src
dep_crates=[--extern,unicase]
comp opts=[-C,opt-level=3]
test file=examples/get
#all paths are relative assuming that the crate resides in workspace/side/http_req
common =..${~/~}..${~/~}simscript${~/~}comm-crate.7b:file
common_test =..${~/~}..${~/~}simscript${~/~}comm-test.7b:file
crate_dir=..${~/~}..${~/~}crates 

include(common);

include(common_test)
```
and
```
# from https://github.com/seanmonstar/unicase
# the repository location - workspace/side/unicase
crate  =unicase
crate main=lib
crate_src=src
dep_crates=[]
comp opts=[-C,opt-level=3]
common =..${~/~}..${~/~}simscript${~/~}comm-crate.7b:file
crate_dir=..${~/~}..${~/~}crates

include(common);
```

Since zipping capabilities may inclue a compression, corresponding crates for that need to be built. More
details are provided in the [SimZip](https://github.com/vernisaz/simple_rust_zip) repository.

### Color
Since the product supports a colorized output, it obeys rules used by [SimColor](https://github.com/vernisaz/simcolor).

## Version
The current version is **1.20.00** (SI edition).

## Scripting examples

Some examples of using **RustBee** can be found [here](https://gitlab.com/tools6772135/rusthub/-/tree/master/src/script).

## SI
People use Python for SI development, however the scripting language is also useful for the purpose.