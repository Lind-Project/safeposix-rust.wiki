## MacBook with M1/M2 chip

1. Install Docker Desktop

2. Start Docker Desktop and open terminal

```
docker pull ubuntu:latest
docker run -it ubuntu:latest /bin/bash
```

3. Now we are in the docker container, install dependencies

```
apt update
apt install git
apt install curl
apt install gcc
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs/ | sh
rustup install nightly
. "$HOME/.cargo/env"
rustup default nightly
```

4. Clone git repo

```
cd home
git clone https://github.com/Lind-Project/safeposix-rust.git
cd safeposix-git
git checkout mac-only
```

5. Build

```
cargo build
```

6. Run test

```
chmod +x gen_netdevs.sh 
./gen_netdevs.sh 
cargo test --lib
```