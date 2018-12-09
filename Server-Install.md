# Server Installation Instructions

Step by step operation to take a VPS or dedicated host from a clean install of Ubuntu 16 to fully installed hosting all required services.

## Pre-Requisites

* This guide assumes that the VPS has already been installed as a clean Ubuntu installation.
  * It was written based on commissioning an Ubuntu 16.04.3 LTS server, but most or all of it should apply equally to other releases.
* It assumes that a synchronised copy of the previous server contents are available at `backupsy.andy-pearce.com`.

## Installation Steps

Note that commands prefixed with `#` should be executed in a root shell and commands prefixed with `$` are executed in a standard shell, typically as user `andy`.

### 1. Security Setup

The first goal is to get the server to a state where it won't be compromised, before putting any data on it.

#### 1a. Change root password

1. Generate a random strong password.

1. Enter a secure note in [LastPass](https://lastpass.com) with title **root@<ip>** and store the new password there.

1. Set the password of the root user.

    # passwd

#### 1b. Set up etckeeper

#### 1c. Set up iptables
