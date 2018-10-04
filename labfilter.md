Occaisonnally I get an urge to massively reduce the number of routes I present to the rest of the network.

I'm not going to claim this is entirely correct yet but it looks like this. The lab is on 172.22.0.0/16.
It also gets dynamic ipv6 addressing from comcast and has a few /48s from ulas.

The total network is 172.20.0.0/14. default gw is on eth0, internal gw on eth1. I stick some dynamic
routes into it via proto 48 for ipv6 mainly and for 172.20.0.0/14. I try to block all fc:: routes
from getting out at all. And I am a default gw for ipv4 and ipv6 for the rest of the network if it
has issues. 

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