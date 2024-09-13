We will be moving progressively with this tutorial. `error.rs` is a file that does not depend on any other file inside the `holo-vrrp` and thus is the most independent file on here. It just describes the errors we will be using through the module, how they are structured and how we will be tracing them. 

Errors are key, and as your module gets bigger you may introduce new custom errors or remove some unused error types depending on what exactly you will be needing. 

For VRRP, we will define the key errors based on what we have defined in our VRRP yang model. 

## <u>interpreting the errors in our yang model into our `error.rs` file.</u>

There are various errors that we try to maintain across our various modules. These include the `IoError` and the `InterfaceError`. These represent errors that are found globally irrespective of the module and what layer we are operating on.  

After these are described, there are errors that are defined in our VRRP yang model, that are custom made for VRRP. [Here is a yang description of an error](https://github.com/holo-routing/holo/blob/754a2a35e8803b5aa5fbe3f94223abfe40d90a50/holo-yang/modules/ietf/ietf-vrrp%402018-03-13.yang#L213) from line 213 to line 242, where the `vrrp global` errors are defined. 

We have: [checksum-error](https://github.com/holo-routing/holo/blob/754a2a35e8803b5aa5fbe3f94223abfe40d90a50/holo-yang/modules/ietf/ietf-vrrp%402018-03-13.yang#L218), [ip-ttl-error](https://github.com/holo-routing/holo/blob/754a2a35e8803b5aa5fbe3f94223abfe40d90a50/holo-yang/modules/ietf/ietf-vrrp%402018-03-13.yang#L224), [version-error](https://github.com/holo-routing/holo/blob/754a2a35e8803b5aa5fbe3f94223abfe40d90a50/holo-yang/modules/ietf/ietf-vrrp%402018-03-13.yang#L230) and [vrid-error](https://github.com/holo-routing/holo/blob/754a2a35e8803b5aa5fbe3f94223abfe40d90a50/holo-yang/modules/ietf/ietf-vrrp%402018-03-13.yang#L236); all defined under [vrrp-error-global](https://github.com/holo-routing/holo/blob/754a2a35e8803b5aa5fbe3f94223abfe40d90a50/holo-yang/modules/ietf/ietf-vrrp%402018-03-13.yang#L213). I would urge you to briefly go through the links above to better understand what we are talking about.   

Let us see how we describe this `vrrp-error-global` and its child errors inside our `error.rs`. 

```rust
// error.rs
use std::fmt::Debug;

#[derive(Debug)]
pub enum GlobalError {
    ChecksumError,
    IpTtlError,
    VersionError,
    VridError,
}

impl std::fmt::Display for GlobalError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            GlobalError::ChecksumError => {
                write!(f, "incorrect checksum received")
            }
            GlobalError::IpTtlError => {
                write!(f, "invalid ttl received. IP ttl for vrrp should always be 255")
            }
            GlobalError::VersionError => {
                write!(
                    f,
                    "invalid VRRP version received. only version 2 accepted"
                )
            }
            GlobalError::VridError => {
                write!(f, "vrid received is not amongst the configured VRIDs")
            }
        }
    }
}
```

This is a descent start for defining what our errors will look like. We have the Global Errors in a single struct, we can debug and display them. 

As previously mentioned however, we have both vrrp specific errors and we have general errors that are not vrrp specific. `GlobalError`, despite the name is a VRRP specific error. 

What are the general errors that exist across a various modules ? `IoError` is a good example. Let us look at how that is defined:

```rust
// error.rs
use std::fmt::Debug;
use std::net::IpAddr;

use tracing::{warn, warn_span};

#[derive(Debug)]
pub enum IoError {
    SocketError(std::io::Error),
    MulticastJoinError(IpAddr, std::io::Error),
    MulticastLeaveError(IpAddr, std::io::Error),
    RecvError(std::io::Error),
    RecvMissingSourceAddr,
    SendError(std::io::Error),
}

impl std::fmt::Display for IoError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            IoError::SocketError(..) => {
                write!(f, "failed to create raw IP socket")
            }
            IoError::MulticastJoinError(..) => {
                write!(f, "failed to join multicast group")
            }
            IoError::MulticastLeaveError(..) => {
                write!(f, "failed to leave multicast group")
            }
            IoError::RecvError(..) => {
                write!(f, "failed to receive IP packet")
            }
            IoError::RecvMissingSourceAddr => {
                write!(
                    f,
                    "failed to retrieve source address from received packet"
                )
            }
            IoError::SendError(..) => {
                write!(f, "failed to send IP packet")
            }
        }
    }
}
```

## <u>Putting the errors under one roof</u>

Looking good...we have one vrrp specific error group defined(`GlobalError`) and one general error group defined (`IoError`). They have both implemented the `std::fmt::Display` trait meaning we will be able to print the errors out on the screen when need be. 

Now what we need to do is keep both of these under the same struct. We will call this struct `Error`. It will hold both the general errors and vrrp specific errors. Here is how the `Error` struct will look like:

```rust
// error.rs
use std::fmt::Debug;
use std::net::IpAddr;

use tracing::{warn, warn_span};

#[derive(Debug)]
pub enum Error {
    // I/O errors
    IoError(IoError),

    // vrrp-ietf-yang-2018-03-13 specific errors
    GlobalError(GlobalError),
}


#[derive(Debug)]
pub enum IoError {
   // defined above...
}


#[derive(Debug)]
pub enum GlobalError {
    // defined above...
}
```

So now, whenever an error occurs, we will be calling ```Error::GlobalError(/*Global Error instance*/)``` or something similar. You may come up with your custom errors that are not specified in your protocol's YANG model if need be, hopefully you know what you are doing when undertaking this action. 

## <u>Logging error like we mean it</u>

We have a good chunk already said and done but one main reason why we have errors in the first place, is for them to be able to be logged and as an engineer you can come along and troubleshoot what went wrong based on these logs. 

For logging, we will have a method named `log(&self)` in the `Error` implementation that will allow us to do this. We use the `tracing` module for this . `tracing` allows us to both do logging and tracing, you may read [here](https://coralogix.com/blog/tracing-vs-logging-what-to-know/) for more details on the difference between the two. 

Let us define our `log(&self)` method inside our `Error`:

```rust
//error.rs
impl Error {
    pub(crate) fn log(&self) {
        match self {
            Error::IoError(error) => {
                error.log();
            }
            Error::GlobalError(error) => {
                match error {
                    GlobalError::ChecksumError => {
                        warn_span!("global_error").in_scope(|| { warn!("invalid checksum received") })
                    },
                    GlobalError::IpTtlError => {
                        warn_span!("global_error").in_scope(|| { warn!("TTL for IP packet is not 255.") })
                    },
                    GlobalError::VersionError => {
                        warn_span!("global_error").in_scope(|| { warn!("invalid version received. only version 2 accepted.") })
                    },
                    GlobalError::VridError => {
                        warn_span!("global_error").in_scope(|| { warn!("vrid is not locally configured. ") })
                    },
                }
            },
        }
    }
}

impl IoError {
    pub(crate) fn log(&self) {
        match self {
            IoError::SocketError(error) => {
                warn!(error = %with_source(error), "{}", self);
            }
            IoError::MulticastJoinError(addr, error)
            | IoError::MulticastLeaveError(addr, error) => {
                warn!(?addr, error = %with_source(error), "{}", self);
            }
            IoError::RecvError(error) | IoError::SendError(error) => {
                warn!(error = %with_source(error), "{}", self);
            }
            IoError::RecvMissingSourceAddr => {
                warn!("{}", self);
            }
        }
    }
}
```  

## <u>Where are we so far ?</u>

So, what have we been doing so far as long as error handling is concerned?

First, we had a clear distinction between two types of errors; those that we can generally find in nearly all modules and those that are specific to the protocol. 

Second, we went into our VRRP YANG module and found a group of erorrs classified under `vrrp-global-error`. This is a VRRP specific error group. We created an enum for them and had the `Display` trait implemented for the struct. We also defined `IoError` enum, which is a general error group that cuts across various protocol implementations in `holo`. We had the specific errors defined for it and implemented a `Display` for it which allows us to properly print the error when building and troubleshooting. 

Third, we had both these general and protocol specific errors put under a single `Error` enum. Granted these two groups (`IoError` and `GlobalError`) are not the only error groups we will have inside our `Error` enum, they are a good starting point with seeing how errors are defined as we move along.  

Finally, we have implemented a `log` method which logs everything we are doing. In `holo` we carry out logging by default to a file `/var/log/holod.log`. This log method allows us to log both `GlobalError` and `IoError`. 

### <u>What next?</u>

We have so far created two main error groups, which is `GlobalError` and `IoError`, then placed them inside the `Error` enum. 

However, we have more error groups, such as `VirtualRouterError` which have not yet been described here. 

In the end, our `Error` enum should look like the following:

```rust
// error.rs
#[derive(Debug)]
pub enum Error {
    // I/O errors
    IoError(IoError),
    InterfaceError(String),

    // vrrp-ietf-yang-2018-03-13 specific errors
    GlobalError(GlobalError),
    VirtualRouterError(VirtualRouterError),
}
```

This is the link to the whole [error.rs file](https://raw.githubusercontent.com/holo-routing/holo/vrrp/holo-vrrp/src/error.rs). 

The file describes a lot more details that what we have covered in this guide so far. Although the file is lengthy, if you did go through this guide and understood the basics of how we build our errors, you should be comfortable to go through the file without much trouble.  Copy and paste the whole file into your `error.rs` and take your time to go through it. It is a lengthy file, but not too complicated; taking your time to go through it will definitely be helpful to you in the long run. 

Finally, let us create a commit showing what we have done so far:

```bash
git add .
git commit 
```

And write the following commit message:
```
vrrp: create and describe errors inside error.rs

We have created error definitions inside the 
error.rs file. Two main types of errors created:

- general errors which are used across most protocols
- protocol specific errors, mostly described inside the 
   protocols YANG model. 
The error definitions have had `Display` trait implemented 
allowing for them to be printed out and `log()` method has 
been implemented in the main `Error` enum allowing for 
logging when the service is already running. Both will be 
used for troubleshooting. 

Signed-off-by: My Name <myname@adomain.com>
```

Save that commit, and now we have properly defined errors which we can use in future. 


*Note:* You may have noticed a pattern with how our commits are structured:

```
[protocol/issue]: [brief-description]

[detailed description]

Signed-off-by: [Full Name] <[email]>
```

This is the general way we structure the commit messages inside `holo`, and we would urge for you to structure the same way, for uniformity purposes. 


With our errors defined, let us look at our `packet.rs` next. 