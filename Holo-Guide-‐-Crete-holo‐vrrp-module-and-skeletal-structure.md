# Initializing the module

I hope by now it's clear that we are writing an implementation of the VRRP version 2 protocol. 

The module that will be managing the project will be called `holo-vrrp`. Let's create it:

```sh
cargo +nightly new holo-vrrp --lib
```

Remember, we are running this command from the project's root directory. 

# Add necessary dependents

Next we need to add the necessary dependencies. 

_**NOTE:**_ When dealing with Cargo dependencies, we don't install our dependency directly on `holo-vrrp`. We go to the root module, install the required dependency and then call it from the workspace inside `holo-vrrp`. If you see any cargo dependencies added in the form of `[dependency-name].workspace = true`, that is why.

Let's add the necessary dependencies: 

```toml
[dependencies]
async-trait.workspace = true
bitflags.workspace = true
bytes.workspace = true
chrono.workspace = true
derive-new.workspace = true
enum-as-inner.workspace = true
ipnetwork.workspace = true
itertools.workspace = true
libc.workspace = true
num-derive.workspace = true
num-traits.workspace = true
rand.workspace = true
serde.workspace = true
serde_json.workspace = true
serde_with.workspace = true
tokio.workspace = true
tracing.workspace = true
yang2.workspace = true
socket2.workspace = true
nix.workspace = true

# local dependencies
holo-northbound = { path = "../holo-northbound" }
holo-protocol = { path = "../holo-protocol" }
holo-utils = { path = "../holo-utils" }
holo-yang = { path = "../holo-yang" }
```

From `[dependencies]` all the way to `nix.workspace`, these are external dependencies that are mostly fetched from the cargo repository online. 

The local dependencies (`holo-northbound`, `holo-protocol`, `holo-utils` and `holo-yang`) have items that we will be using during the course of our development. We have already seen how we add the Yang files to `holo-yang` and later on we will see how we utilize it. We will also see the necessity of the rest of the files as we go on. 

# Creating the skeletal structure. 

With the dependencies created, we will now need to setup how our project structure will look like. 

You will need to create various files, your project structure should look like this:

```tree
├── Cargo.toml
├── LICENSE
└── src
    ├── debug.rs
    ├── error.rs
    ├── events.rs
    ├── instance.rs
    ├── interface.rs
    ├── lib.rs
    ├── network.rs
    ├── northbound
    │   ├── configuration.rs
    │   ├── mod.rs
    │   ├── notification.rs
    │   ├── state.rs
    │   └── yang.rs
    ├── packet.rs
    ├── southbound.rs
    └── tasks.rs

3 directories, 17 files

```

Each of the files is obviously at this point empty. Hopefully you went through Rust and cargo basics and understand what the `lib.rs` file is used for. Let us populate it with the necessary modules present in our library:

```rust
// lib.rs
pub mod debug;
pub mod error;
pub mod events;
pub mod instance;
pub mod interface;
pub mod network;
pub mod northbound;
pub mod packet;
pub mod southbound;
pub mod tasks;
```

We will also populate our `northbound/mod.rs` file with:

```rust
// northbound/mod.rs
pub mod configuration;
pub mod notification;
pub mod state;
pub mod yang;
```

On the `northbound/mod.rs`, there is more content that we will be adding. But that bridge hasn't been reached yet. 
Regardless, let's give a brief overview of some of the more important files in the directory:

### packet.rs 

This describes the structure of the various packets required by said protocol (in this case vrrp). They are held in structs that have the fields of the packet properly defined. 

### network.rs

Holds functions that: 
- create the sockets for communication. 
- has read loops waiting for incoming information. 
- has write loops that are constantly ready to send data out. 

### interface.rs 

Since vrrp is an interface based protocol, this is the core of this library. It describes an interface, the metadata and all the vrrp instances that will be running under it. 

### instance.rs 

contains a vrrp instance (there can be multiple vrrp instances under one interface). Each of these instances is what creates an independent virtual router. 

### tasks.rs

Communication in holo is through channels ([more details here](https://tokio.rs/tokio/tutorial/channels)). There are channels that are used throughout the `holo` routing suite and there are those that are specific to a protocol. This file defines channels specific to `holo-vrrp` and also contains some handlers for some channel creation functionality. 

### events.rs

A general file handling various activities happening in the protocol. 

### southbound.rs

This is our window through which we can make system calls. It links us with Ibus which in turn links us to netlink (from `holo-interface`). This will be how we maintain communication with the kernel. 

### northbound/configuration.rs

These contains callbacks and supporting statements for configurations that the user has set. configurations include such items as advertisement interval, whether preemption has been allowed etc. 

### northbound/state.rs

Handles the current state of various vrrp aspects (such as last advertisement etc). 

### northbound/yang.rs

Maps various structs we have in the `holo-vrrp` to their respective yang elements. 

Above are mostly one liners describing what we will be dealing with but we will definitely dive deeper into them and get more clarity in terms of how they work and function as we move along. 

Next, we want to get started with creating our packets in `packet.rs`. 