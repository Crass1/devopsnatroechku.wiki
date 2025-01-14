listen-on port 53 { 127.0.0.1; 192.168.77.70; };
 allow-query { 127.0.0.0/8; 192.168.77.0/24; };
 allow-recursion { 127.0.0.0/8; 192.168.77.0/24; };
 allow-transfer { none; };
 forwarders { 8.8.8.8; 8.8.4.4; };
 
 
zone "m55.space" {
     type master;
     file "/var/lib/bind/db.m55.space"; 
 #    allow-transfer { 192.168.72.9; };
};

zone "77.168.192.in-addr.arpa" {
     type master;
     file "/var/lib/bind/db.192.168.77";
 #    allow-transfer { 192.168.72.9; };
};



$TTL 86400 ;
@ IN SOA dns-1.m55.space. root.m55.space. (
         2024082106 ; Serial
         600 ; Refresh
         3600 ; Retry
         1w ; Expire
         360 ) ; Negative Cache TTL
		 
		 
@ IN NS dns-1.m55.space.

@       IN A 192.168.77.1
mkr     IN A 192.168.77.1
dns-1   IN A 192.168.77.70
pve8    IN A 192.168.77.77
proxmox IN CNAME pve8

$TTL 86400 ;
@ IN SOA dns-1.m55.space. root.m55.space. (
         2024082106 ; Serial
         600 ; Refresh
         3600 ; Retry
         1w ; Expire
         360 ) ; Negative Cache TTL
		 
		 
@ IN NS dns-1.m55.space.

77 IN PTR pve8.m55.space.
70 IN PTR dns-1.m55.space.
1 IN PTR mkr.m55.space.