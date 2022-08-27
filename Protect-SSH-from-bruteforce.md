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
4. Restart
```
sudo systemctl restart fail2ban 
```
5. Check Status
```
fail2ban-client status sshd
```