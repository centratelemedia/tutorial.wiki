1. Install aplikasi fail2band
```
sudo apt update && sudo apt install --assume-yes fail2ban
```

2. Enabled service
```
sudo systemctl enable fail2ban
```
3. Configure
```
nano /etc/fail2ban/jail.conf
```

fail2ban-client status sshd