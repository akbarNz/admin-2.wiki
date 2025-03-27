
# TP 4 step :

```
sudo apt update 
sudo apt install -y bind9 
```
### Dans /etc/bind/named.conf.options : 

```
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

```
### Dans /etc/bind/named.conf.local : 

```
zone "l2-5.ephec-ti.be." {
  type master;
  file "/etc/bind/l2-5.zone";
  allow-transfer {
    none;
  };
};

```

