

According to [RFC 7950](https://datatracker.ietf.org/doc/html/rfc7950), YANG(Yet Another Next Generation) is a data modelling language used to model configuration data, state data, Remote Procedure Calls and notifications for network management protocols. This basically means that it gives you the structure of how your data should look, the types it should have etc...you as the developer take this structure and build the RFCs, notifications and network management protocols on top of it. 

This is a small snippet from the IETF YANG model of VRRP:

```yang
  grouping vrrp-global-state-attributes {
    description
      "Group of VRRP global state attributes.";

    leaf virtual-routers {
      type uint32;
      description
        "Number of configured virtual routers.";
    }

    leaf interfaces {
      type uint32;
      description
        "Number of interfaces with VRRP configured.";
    }
  }
```

This tells you that there is a group of attributes called vrrp global state. This group of attributes contains an item called `virtual-routers`, which is the number of virtual routers and `interfaces` which is the number of interfaces. This does not give us specific pieces of information, such as the name of an attribute etc...it just tells us the structure of how the attributes should look like. 

## Emphasis on structure

In the introduction, we mentioned our commitment to maintaining a very solid structure in holo. This is crucial, yet it can be challenging to achieve consistently. YANG models play a pivotal role in this effort by providing a structured blueprint that helps us define and describe the various protocols we implement. In holo, every networking protocol begins with a YANG model, ensuring that we clearly understand what we will be calling and how the data should be structured.

However, it's worth noting that YANG can become quite complex and confusing, especially when dealing with intricate protocols. Fortunately, we rarely need to write YANG models from scratch. Many popular networking protocols already have well-defined YANG models available (you can explore them [here](https://github.com/YangModels/yang)). This resource significantly eases the burden of YANG modeling and allows us to focus more on implementing and refining our protocols.


## Cloning the project 

We've been all talk so far...let's start getting out hands dirty. 

Clone the repo and jump to the v0.5.0 tag. Jump to the directory you want to be running the project from and run the following commands:


```bash
git clone https://github.com/holo-routing/holo
git checkout tags/v0.5.0
# this moves you to a new branch called guide. 
# call the branch whatever you want. 
git switch -c guide
```

If you run `ls`, you should see a list of the holo modules and the supporting directories / files. The module we are concerned with at the time being is the `holo-yang` module, where we want to put our IETF yang module. 

So let's move there:

```sh
cd holo-yang/modules/
ls
```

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

