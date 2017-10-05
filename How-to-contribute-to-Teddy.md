Install Rust environment

* https://www.rust-lang.org/

Don't be shy, and trust shell to install rust environment 

    curl https://sh.rustup.rs -sSf | sh

You should have latest Rust version, as of today 1.20.0.
check version 

    rustc --version
    rustc 1.20.0 (f3d6973f4 2017-08-27)

If you're not on 1.20.0, just upgrade your Rust env with rustup

    rustup update

Then fetch the source and have a first try

    git clone git@github.com:hgomez-sonarsource/Teddy.git
    cd Teddy
    cargo run

You should see 

    Compiling teddy v0.1.0 (file:///home/henri/Documents/Sonar/GitHub/Teddy)
    Finished dev [unoptimized + debuginfo] target(s) in 0.31 secs
     Running `target/debug/teddy`
    Teddy says: Hello World!

Congrats, you're now ready to join the fun !