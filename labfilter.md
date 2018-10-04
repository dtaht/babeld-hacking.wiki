Occaisonnally I get an urge to massively reduce the number of routes I present to the rest of the network.

I'm not going to claim this is entirely correct yet but it looks like this.
````
out if eth1 ip 172.22.0.0/16 eq 16 allow
out if eth1 ip 0.0.0.0/0 eq 0 allow
out if eth1 eq 48 allow

out if eth1 eq 0 allow
out if eth1 eq 60 allow
out if eth1 src-ip ::/60 eq 60 allow
out if eth1 src-ip ::/0 eq 0 allow
out if eth1 deny

in if eth0 ip fc::/8 ge 8 deny # used by rtod for test routes
in if eth0 src-ip fc::/8 ge 8 deny # used by rtod for test routes

redistribute ip fc::/8 ge 8 deny
redistribute src-ip fc::/8 ge 8 deny
redistribute ip 0.0.0.0/0 eq 0 allow
redistribute ip 172.22.0.0/16 eq 16 allow
redistribute ip 172.20.0.0/14 eq 16 allow
redistribute proto 44 allow

out if eth0 ip 172.20.0.0/14 eq 14 allow 
out if eth0 ip 0.0.0.0/0 eq 0 allow
out if eth0 eq 0 allow
out if eth0 eq 60 allow
out if eth0 src-ip ::/60 eq 60 allow
out if eth0 src-ip ::/0 eq 0 allow
out if eth0 proto 44 allow
out if eth0 deny

redistribute local deny
redistribute deny
````