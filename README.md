# Raspberry Pi 4 Honeypot

## Goal
I am using a Raspberry Pi 4 to build a honeypot. The goal of this project is to strengthen my cybersecurity knowledge and learn bash commands. As I build, I am keeping track of every command I use and what it does, and documenting the process and everything I did.

## Hardware and software
- Raspberry Pi 4 (4GB RAM)
- Raspberry Pi OS Lite (64-bit), based on Debian 13
- MacBook, used to access the Pi over SSH

## Setup log

### 1. Flashing and first boot
I assembled the Pi and flashed Raspberry Pi OS Lite (64-bit) onto a microSD card using Raspberry Pi Imager. In the Imager settings I created a user and password and enabled SSH. Once it booted, I logged in and updated everything.

### 2. SSH key authentication
I generated a key pair: a public key, which stays on the Pi, and a private key, which stays on my Mac, the machine I use to access the Pi. The keys work like a lock and key. The public key is the lock, which sends a challenge that only the private key on my Mac can answer. I also set a passphrase to unlock the private key, so it is harder for someone else to use if they get the file.

### 3. Disabling password login
I disabled password login over SSH, so that only a machine holding the private key can access the Pi. Passwords can be guessed or brute-forced, while keys are not realistically brute-forceable, so disabling passwords removes the most common attack route against SSH.

To make sure it worked, I tested in a new terminal window and kept my original window open, so I could not get locked out if something went wrong. The new window asked for my key passphrase instead of a password, and a login attempt with keys turned off was rejected.

I also changed my account password with `passwd`.

### 4. Firewall
I installed ufw (Uncomplicated Firewall) and set the baseline to block all
incoming connections unless I write a rule that allows them. I let the Pi make
outgoing connections freely so updates and downloads still work. I then allowed
incoming SSH (port 22, TCP) only from devices on my home network.

I chose default deny because if I forget about a service or install something
new, incoming connections to it are blocked until I explicitly allow them, so a
mistake fails safely. This follows the principle of least privilege, where
something only has access to what it needs to do its job. For example, my
firewall only allows port 22, and only from my home network.

I allowed SSH before enabling the firewall so I wouldn't lock myself out, then
tested from a second terminal window. I also ran `sudo ss -tlnp` to check which
services were listening, and only SSH was.

## What I learned
- How to set up a Raspberry Pi
- How to create SSH keys
- The difference between a public and a private key
- The difference between a password and a passphrase
- Why you should test a security change before closing your working session
- How to set up a firewall with a default-deny policy
- Least privilege where something has access only to what it needs to do its job

## Command log
See `commands.md`.
