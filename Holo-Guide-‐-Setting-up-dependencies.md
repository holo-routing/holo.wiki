# External dependencies. 

It would be great if we could start dealing with holo off the bat, but unfortunately holo doesn't exist in a vacuum (get it ? holo...vacuum). 

Away from the dry jokes, we have dependencies we need to install on our machine before we get started. 

## Ubuntu / Debian

Run [this script](https://gist.github.com/Paul-weqe/97fadd62ca785daf319f30839f96e635) to install required dependencies. If Rust is already installed, you can omit lines 8 and 9.

## Other OSes

You'll need to install:

 - [Git](https://git-scm.com/downloads)
 - [Rust](https://www.rust-lang.org/tools/install)
 - [Gcc / cc](https://gcc.gnu.org/gcc-14/)
 - [Cmake](https://cmake.org/getting-started/)
 - [libyang](https://github.com/CESNET/libyang): our yang2 / yang3 libraries are built on top of this, therefore it needs to be installed
 - [protoc](https://protobuf.dev/downloads): used for our gRPC connections

We should also remember to install the nightly toolchain in rust:

```sh
rustup update
rustup update nightly
```

Holo uses some nightly features at the time being, so this is necessary for it to run. 

# Cloning the repository

Once the various external dependencies are set up, we can now get started. 

Clone the repository and switch to the `guide` branch:

```bash
git clone https://github.com/holo-routing/holo
git checkout tags/v0.5.0
# this moves you to a new branch called guide. 
# call the branch whatever you want. 
git switch -c guide
```

We have jumped to the project's v0.5.0, since that is what this tutorial will be based on. If you view the repository at a later date, the VRRP protocol might already have been implemented and this whole journey may not make so much sense, maybe just as a follow along. 

# Project structure

After cloning, you'll see the following directories and files:

```
├── Cargo.lock
├── Cargo.toml
├── INSTALL.md
├── LICENSE
├── README.md
├── codecov.yml
├── docker
├── holo-bfd
├── holo-bgp
├── holo-daemon
├── holo-interface
├── holo-keychain
├── holo-ldp
├── holo-northbound
├── holo-ospf
├── holo-policy
├── holo-protocol
├── holo-rip
├── holo-routing
├── holo-tools
├── holo-utils
├── holo-yang
├── proto
├── rustfmt.toml
└── target

19 directories, 7 files
```

If you have dealt with networking protocols, some of these should already look familiar(OSPF, BGP, BFD...). Feel free to jump in there and have a look at how a `holo` module is structured. 

The `holo-daemon` module contains the main function, while `holo-yang` is where we'll focus on setting up the YANG module for VRRP. 

Let's move there:

```sh
cd holo-yang/modules/
```

# Holo YANG

The structure you see should be roughly similar to what we have in [YangModels/yang](https://github.com/YangModels/yang/tree/main/standard), where we source most of our models. We don’t add all models at once; instead, we upload them as needed. For this tutorial, we’ll add the VRRP model.

## Download and Placement

### 1. Navigate to the Modules Directory:

Go to `[project-root]/holo-yang/modules`

### 2. Download the VRRP YANG Model:

Run the following command to download the VRRP YANG model:

```sh
cd ietf
wget https://raw.githubusercontent.com/YangModels/yang/main/standard/ietf/RFC/ietf-vrrp%402018-03-13.yang
```
Alternatively, you can [download the file here](https://raw.githubusercontent.com/YangModels/yang/main/standard/ietf/RFC/ietf-vrrp%402018-03-13.yang) and move it to `[project-root]/holo-yang/modules/ietf`

### 3. Verify the file:

Check that the file is in the correct directory by listing the contents.
An `ls` should show you the following files:

```
├── iana-bfd-types@2021-10-21.yang
├── iana-bgp-community-types@2023-07-05.yang
├── iana-bgp-notification@2023-07-05.yang
├── iana-bgp-rib-types@2023-07-05.yang
├── iana-bgp-types@2023-07-05.yang
├── iana-if-type@2017-01-19.yang
├── iana-routing-types@2018-10-29.yang
├── ietf-bfd@2022-09-22.yang
├── ietf-bfd-ip-mh@2022-09-22.yang
├── ietf-bfd-ip-sh@2022-09-22.yang
├── ietf-bfd-types@2022-09-22.yang
├── ietf-bgp@2023-07-05.yang
├── ietf-bgp-capabilities@2023-07-05.yang
├── ietf-bgp-common@2023-07-05.yang
├── ietf-bgp-common-multiprotocol@2023-07-05.yang
├── ietf-bgp-common-structure@2023-07-05.yang
├── ietf-bgp-neighbor@2023-07-05.yang
├── ietf-bgp-policy@2023-07-05.yang
├── ietf-bgp-rib@2023-07-05.yang
├── ietf-bgp-rib-attributes@2023-07-05.yang
├── ietf-bgp-rib-tables@2023-07-05.yang
├── ietf-if-extensions@2023-01-26.yang
├── ietf-if-vlan-encapsulation@2023-01-26.yang
├── ietf-inet-types@2013-07-15.yang
├── ietf-interfaces@2018-02-20.yang
├── ietf-ip@2018-02-22.yang
├── ietf-ipv4-unicast-routing@2018-03-13.yang
├── ietf-ipv6-router-advertisements@2018-03-13.yang
├── ietf-ipv6-unicast-routing@2018-03-13.yang
├── ietf-isis@2022-10-19.yang
├── ietf-key-chain@2017-06-15.yang
├── ietf-mpls@2020-12-18.yang
├── ietf-mpls-ldp@2022-03-14.yang
├── ietf-mpls-ldp-extended@2022-03-14.yang
├── ietf-netconf-acm@2018-02-14.yang
├── ietf-ospf@2022-10-19.yang
├── ietf-ospf-sr-mpls@2024-01-18.yang
├── ietf-ospfv3-extended-lsa@2024-06-07.yang
├── ietf-rip@2020-02-20.yang
├── ietf-routing@2018-03-13.yang
├── ietf-routing-policy@2021-10-11.yang
├── ietf-routing-types@2017-12-04.yang
├── ietf-segment-routing@2021-05-26.yang
├── ietf-segment-routing-common@2021-05-26.yang
├── ietf-segment-routing-mpls@2021-05-26.yang
├── ietf-tcp@2022-09-11.yang
├── ietf-tcp-common@2023-04-17.yang
├── ietf-vrrp@2018-03-13.yang
└── ietf-yang-types@2013-07-15.yang
```

Can you look at all those yang models, well we have more we will still be working on in future.

Next step, make sure this file is called properly from our Rust program (now the fun begins).

## Update Rust code

### 1. Modify `lib.rs`

Navigate to the `[project-root]/holo-yang/src/lib.rs` file. This is a Rust file with a list of the YANG module together with various helper functions you don't need to worry about yet. 

Currently our main concern is to get the VRRP yang model added to the list of yang models. 

### 2. Add to `YANG_EMBEDDED_MODULES` 

Locate the `YANG_EMBEDDED_MODULES` definition and include the VRRP model:

```rust
// [project-root]/holo-yang/src/lib.rs
pub static YANG_EMBEDDED_MODULES: Lazy<EmbeddedModules> = Lazy::new(|| {
    hashmap! {
        ...
        EmbeddedModuleKey::new("ietf-vrrp", Some("2018-03-13"), None, None) =>
            include_str!("../modules/ietf/ietf-vrrp@2018-03-13.yang"),
    }
});
```

Inside the "..." is the list of yang modules and their content. We are going to add the vrrp yang module to this list:

### 3. Add to `YANG_IMPLEMENTED_MODULES`

Similarly, update the `YANG_IMPLEMENTED_MODULES` list:

```rust
// [project-root]/holo-yang/src/lib.rs
pub static YANG_IMPLEMENTED_MODULES: Lazy<Vec<&'static str>> =
    Lazy::new(|| {
        vec![
            ...
            "ietf-vrrp"
        ]
    });
```

## Checkpoint. 

Let us build the project to make sure everything is running fine:

```bash
cargo +nightly build
```

If it doesn't throw any errors, we commit our progress to git:

```bash
git add .
git commit
```

In the commit message: 

```
yang: add vrrp yang module. 

checkpoint 1
Add the vrrp yang module inside the `[project-root]/holo-yang/modules`
modify the holo-yang lib.rs

Signed-off-by: My Name <myname@adomain.com>
```
We have our first checkpoint. Way to go partner !!!

# Next Steps

With VRRP YANG model added, next we are creating the `holo-vrrp` module and start looking into how we structure it. 