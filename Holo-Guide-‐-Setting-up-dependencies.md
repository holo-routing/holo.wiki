# External dependencies. 

It would be great if we could start dealing with holo off the bat, but unfortunately holo doesn't exist in a vacuum (get it ? holo...vacuum). 

Away from the dry jokes, we have dependencies we need to install on our machine before we get started. 

## Ubuntu / Debian

Run [this script](https://gist.github.com/Paul-weqe/97fadd62ca785daf319f30839f96e635) to install required dependencies. If Rust is already installed, you can omit lines 8 and 9.

Once the script is done, there will be a holo directory in your home directory (`~`). This is our project's root directory. Feel free to move the directory somewhere you feel comfortable with the project being located. 

## Other OSes

You'll need to install:

 - [Git](https://git-scm.com/downloads)
 - [Rust](https://www.rust-lang.org/tools/install)
 - [Gcc / cc](https://gcc.gnu.org/gcc-14/)
 - [Cmake](https://cmake.org/getting-started/)
 - [libyang](https://github.com/CESNET/libyang): our yang2 / yang3 libraries are built on top of this, therefore it needs to be installed
 - [protoc](https://protobuf.dev/downloads): used for our gRPC connections

# Cloning the repository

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

The structure you see should be roughly similar to what we have in https://github.com/YangModels/yang/tree/main/standard, which is where most of the standard modules can be found. This should not be any surprise as that is where we are getting most of our YANG models from. 

We however don't dump all those models into the project at once. We upload them one at a go, when working on a specific potocol. Now that that's said, lets upload our vrrp moel in here. 

Remember, we are at `[project-root]/holo-yang/modules`

So, from here we run the following:
```sh
cd ietf
wget https://raw.githubusercontent.com/YangModels/yang/main/standard/ietf/RFC/ietf-vrrp%402018-03-13.yang
```

Orr...you could just download the yang file from [here](https://raw.githubusercontent.com/YangModels/yang/main/standard/ietf/RFC/ietf-vrrp%402018-03-13.yang), then move it to the `[project-root]/holo-yang/modules/ietf`. 

First piece of magic is done, we have our yang module here. Type `ls` to confirm it's in. Your ietf directory should have the following files now:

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

Navigate to the `[project-root]/holo-yang/src/lib.rs` file. This is a Rust file with a list of the YANG module together with various helper functions you don't need to worry about yet. 

Currently our main concern is to get the VRRP yang model added to the list of yang models. 

Now, in the `lib.rs` file jump to the `YANG_EMBEDDED_MODULES` hashmap. Should be fairly easy to spot, the line describing it starts with:

```rust
pub static YANG_EMBEDDED_MODULES: Lazy<EmbeddedModules> = Lazy::new(|| {
    hashmap! {
        ...
    }
});
```

Inside the "..." is the list of yang modules and their content. We are going to add the vrrp yang module to this list:

```rust
pub static YANG_EMBEDDED_MODULES: Lazy<EmbeddedModules> = Lazy::new(|| {
    hashmap! {
        ...
        EmbeddedModuleKey::new("ietf-vrrp", Some("2018-03-13"), None, None) =>
            include_str!("../modules/ietf/ietf-vrrp@2018-03-13.yang"),
    }
});
```

Next, we move to the `YANG_IMPLEMENTED_MODULES` list and do pretty much the same thing, only this time specifying the protocol only. This is essentially the yang modules that can be instantiated. 

```rust
pub static YANG_IMPLEMENTED_MODULES: Lazy<Vec<&'static str>> =
    Lazy::new(|| {
        vec![
            ...
            "ietf-vrrp"
        ]
    });
```