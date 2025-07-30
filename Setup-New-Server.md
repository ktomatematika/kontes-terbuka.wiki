This document was made when the author set up a new staging server in July 2025.
The purpose of this document is to help anybody who wants to set up a new server
in the future and also a reminder for the author. This document may not be
relevant to setup a new server in the future if the tech stack or version of the
framework is changed drastically.

You can ask any question about this document to the original author,
[GPR](https://github.com/gagahpangeran), via email to <gpr@gagahpangeran.com>.

## Tech Stack

As of this document written, here is the tech stack of production server.

- **Operating System:** Ubuntu 16.04.7
- **Web Framework:** Ruby on Rails 4.2.11.3 with Ruby 2.5.0
- **Database:** Postgresql 9.5

As you can see, all of them are very outdated. There is a plan to update all of
this tech stack to the latest version. But for now, this document will explain
how to set up a new staging server using newer OS Ubuntu 24.04.

## Prerequisites

- Good knowledge about linux command line.
- ssh access to the new staging server.
- ssh access to the production server. (optional, just to check some config
  file)
- Good problem solving skill and patience to deal with every strange error that
  appears.

## Initial Set Up

This document assumes you are using a digital ocean droplet with Ubuntu 24.04 as
the new staging server. After creating the droplet and successfully login with
`root` user to the server via ssh, please do the
[initial server setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu).

Create a new user ktom with sudo privilege. You may create a new user with a
different username other than ‘ktom’, but it will be easier to follow this
document if you use ‘ktom’ as the username. After this, you should login via ssh
with ‘ktom’ user instead of `root` user. The rest of this document will assume
you are always logged in as `ktom` user.

Lastly, run these two command to install `software-properties-common`.

```bash
sudo apt update
sudo apt install software-properties-common
```

## Installing rvm

We will use [rvm](https://github.com/rvm/rvm/) to install ruby. From the
[rvm docs](https://github.com/rvm/rvm/?tab=readme-ov-file#any-other-operating-system),
make sure `curl` and `gpg2` is installed and then run this script.

```bash
curl -sSL https://get.rvm.io | bash -s stable
```

After that, add these two lines to `.bashrc`.

```bash
export PATH="$PATH:$HOME/.rvm/bin"
source /home/ktom/.rvm/scripts/rvm
```

Then logout and login again to load the rvm binary. You can check that rvm is
successfully installed with this command.

```bash
rvm -v
```

## Installing ruby

We will install ruby version 2.5.0. This version is very outdated and still
using openssl 1.1 as a dependency. Meanwhile Ubuntu 24.04 is already dropping
openssl 1.1 and using openssl 3.0 instead. So we must compile openssl 1.1
manually before installing ruby 2.5.0 with rvm.

### Compiling openssl 1.1

Run this command one by one to compile openssl 1.1. If you get dependency issues
or any error when doing this, please solve it by yourself.

```bash
mkdir -p $HOME/.local/openssl-1.1
cd /tmp
wget https://www.openssl.org/source/openssl-1.1.1w.tar.gz
tar xzf openssl-1.1.1w.tar.gz
cd openssl-1.1.1w
./config --prefix=$HOME/.local/openssl-1.1 shared
make -j$(nproc)
make install
```

We successfully compile and install openssl 1.1 in `.local/openssl-1.1`.

### Installing ruby 2.5.0

Install the ruby system package. rvm will use this for compiling the ruby 2.5.0.

```bash
sudo apt install ruby
```

Install ruby 2.5.0 using rvm. As always, if you get any error, please solve it
by yourself.

```bash
rvm install 2.5.0 --with-openssl-dir=$HOME/.local/openssl-1.1
```

After that, set ruby 2.5.0 as default.

```bash
rvm --default use 2.5.0
```

Verify that you successfully installed ruby 2.5.0.

```bash
ruby --version
```

Verify that ruby 2.5.0 is using openssl 1.1.

```bash
ruby -ropenssl -e 'puts OpenSSL::OPENSSL_VERSION'
```

_WIP_
