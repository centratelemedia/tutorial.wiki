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


```
Configuring fail2ban

The default configuration should be sufficient in most cases. However, it’s good to understand what the defaults are and how you can adjust them to your needs.

With the standard configuration fail2ban will protect SSH server and will block the malicious party for 10 minutes after 5 failed login attempts within 10 minutes timeframe. The default config file can be found at /etc/fail2ban/jail.conf. The file is well documented and mostly self-explanatory. Keep in mind that you should not make any changes to that file as it might be overwritten during fail2ban upgrade.

In case you need to adjust the configuration, create /etc/fail2ban/jail.local config file with the desired changes. It is advised not to add default values to that file, but only the values you want to customize.

For example, if you want to change the default ban duration (bantime) and the number of failed attempts (maxretry) you should add the following config to /etc/fail2ban/jail.local:

[sshd]
#Set ban time to 5 minutes
bantime = 300
#Decrease the number of failed login attempts before banning to 3
maxretry=3

After changing the configuration remember to restart the service:

$ sudo systemctl restart fail2ban

For more config options see comments in /etc/fail2ban/jail.conf or read the manual (man jail.conf).
Using fail2ban with ufw

ufw (Uncomplicated Firewall) is another tool for managing firewall that has recently became a standard across different Linux distributions. With the default configuration fail2ban uses iptables to block traffic; however, it is also possible to configure fail2ban to use ufw to manage rules.

It requires adding banaction=ufw entry in /etc/fail2ban/jail.local config file.

It can be set either globally (for all jails) in the DEFAULT section:

[DEFAULT]
banaction=ufw

Or for a specific jail:

[sshd]
banaction=ufw

Configuration with Ansible

The simplest way to configure fail2ban with Ansible is to upload jail configuration file (jail.local) using the template task:

- name: upload fail2ban configuration
  template:
    src: jail.local
    dest: /etc/fail2ban/jail.local- name: restart fail2ban
  service:
    name: fail2ban
   state: restarted

Service restart is required for the changes to take effect.
Conclusion

Fail2ban is a reasonable countermeasure against brute-force attacks targeting SSH (as well as other services that are out of the scope of this tutorial). It is easy to install, and in most cases, it doesn’t require additional configuration. We highly recommend to use it on all Internet-facing servers.

(Background vector created by freepik — [www.freepik.com](http://www.freepik.com/))

Thanks to Krzysztof Magiera and Roman Marczewski
```