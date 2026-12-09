Securing My Home Ubuntu Server: Firewall, SSH Keys and fail2ban (Part 2)

I'm still a beginner. This is what I learned while locking down the Ubuntu Server I built in Part 1. [[Link to Part 1](https://github.com/tubonemi-morris/ubuntu-server-journey)

<img width="901" height="573" alt="image" src="https://github.com/user-attachments/assets/3323b3a1-4db1-470a-8765-4bfbfbafd82f" />

**Why bother securing a home server?**
My server sits behind my home router, so I wasn’t sure security even mattered. I did a little research about securing server and also watched some videos. The short answer: it’s still worth learning now, because the habits carry over to real servers, and employers like to see them.

I did four things: a firewall, SSH keys, a decision about passwords, and fail2ban.

**Step 1: Turning on the firewall (UFW)**
A firewall decides which doors on the server are open. Ubuntu comes with one called UFW, but it’s switched off by default.
The most important lesson: allow SSH before you turn the firewall on. If you don’t, you can lock yourself out of your own server.

<img width="922" height="322" alt="image" src="https://github.com/user-attachments/assets/f384faa3-0904-4973-81d6-8296cc28e065" />

        sudo ufw status
        sudo ufw allow OpenSSH
        sudo ufw default deny incoming
        sudo ufw default allow outgoing
        sudo ufw enable
        sudo ufw status verbose

 In my own words: “deny incoming” means everything trying to reach the server is blocked unless I allowed it, and “allow outgoing” means the server can still go online normally.

I didn’t close my first SSH window. I opened a second terminal and logged in again to make sure I wasn’t locked out. It worked.

<img width="546" height="103" alt="image" src="https://github.com/user-attachments/assets/219477d6-a090-42dd-9319-db4ffa6786dd" />

<img width="904" height="361" alt="image" src="https://github.com/user-attachments/assets/9c8aa91b-b54a-4c90-bc84-95c95c488ec4" />

**Step 2: SSH keys (logging in without a password)**

An SSH key is like a lock and a key. The public key goes on the server, which is the lock. The private key stays on my laptop, which is the key. When they match, the server lets me in with no password.
On my main laptop:

          ssh-keygen -t ed25519
          
  Then I copied the public key (the file ending in .pub) and pasted it into this file on the server: nano ~/.ssh/authorized_keys
One thing confused me: I wondered if I should type .pub at the end when pasting. You shouldn't. .pub is only the file name, not part of the key.
I opened a new terminal, and it logged me in without asking for a password.
I also backed up my private key to a safe place. If I lose it, I’d have to log in on the server laptop’s own keyboard. I never share that file, only the .pub one.

<img width="1100" height="684" alt="image" src="https://github.com/user-attachments/assets/cf47e917-0889-4954-9dcb-2acc639a065e" />

**Step 3: I chose NOT to turn off password login**

Many guides say to disable password login after setting up keys. I almost did, then I asked myself whether it really fits my situation.

a. My server is only on my home network, not exposed to the internet.

b. I want to log in from my phone and other laptops, and I don’t want to copy my private key onto every device.

So I kept passwords on and used a strong password instead. I learned that security isn’t one checklist. It depends on what’s exposed and how you use it. I also decided never to port-forward SSH to the internet.

**Step 4: fail2ban (the fun one)**

fail2ban reads the login logs, and if one device keeps failing to log in, it blocks that device for a while.

          sudo apt install fail2ban
          sudo nano /etc/fail2ban/jail.local
          
My settings: <img width="963" height="487" alt="image" src="https://github.com/user-attachments/assets/19dd15a8-b91b-401d-a300-7abf7b46282c" />

In my own words:

maxretry = 5: five wrong tries

findtime = 10m: within ten minutes

bantime = 1h: and the device is blocked for one hour

Then I tested it on purpose. From another laptop, I typed the wrong password several times. Then, on the server:

    sudo fail2ban-client status sshd

The laptop’s IP address showed up under Banned IP list. It worked, and it was satisfying to see it block me.

<img width="984" height="516" alt="image" src="https://github.com/user-attachments/assets/2ec2540d-e340-462a-9743-e1468a986f66" />

**What I learned**

a. Allow SSH before enabling the firewall. I’m glad I kept a second window open to test.

b. Keys are safer than passwords, but only if you back up the private key.

c. Security depends on the situation. Skipping one step on purpose, with a reason, is fine.

d. Test your own setup. Getting banned on purpose taught me more than reading about it.

e. Asking questions helped. I researched and also used Claude to understand what each command did, and I asked questions like “do I really need this?” before blindly following steps.

What’s next:

Creating a second user and practicing file permissions, then a Samba file share and a backup script.

If you’re learning too, tell me what you’d like me to try next.
    
