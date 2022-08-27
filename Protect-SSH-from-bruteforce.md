Sumber referensi

[Cara installasi](https://www.simplified.guide/ssh/auto-block-failed-attempts)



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

[Monitoring Status](https://blog.swmansion.com/limiting-failed-ssh-login-attempts-with-fail2ban-7da15a2313b)

5. Check Status
```
fail2ban-client status sshd
```

6. Check service yang sedang dimonitor oleh fail2band
```
fail2ban-client status
```

7. dalam hal ini kita ingin memonitor ssh
```
sudo fail2ban-client status sshd
```