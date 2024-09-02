With our YANG models up and running, let us set up the actual structure of our protocol and it's module. 

Let's first start by creating the module. We will call it `holo-vrrp`. Here is the command. Remember, we are running this command in the projects root directory.

Let's run the following on our terminal:
```bash
cargo new holo-vrrp
```

This creates a new `holo-vrrp` module, that will be automatically be added as a member in the `holo` workspace. You can confirm this by looking at the top of the `Cargo.toml` in the root directory. It contains a list of the workspace's members and now `holo-vrrp` should be one of them. 

Awesome, now that `holo-vrrp` is now part of the exclusive holo membership club, let's get the relevant dependencies added to the module. 