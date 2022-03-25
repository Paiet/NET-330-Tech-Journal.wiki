BGP path state vector protocol
  - Control by a single entity
  - around 90000 as peers 
  - manual config on each end (ip, passphrase, names)
  - BGP runs over TCP on port 179
  - after 60 it sends a keep alive
  - unless really big most only peer with isp
  -  has all the path of each as number in the routing table
    - each router has its on ip table + as table
  - math is hard 

BGP Rules
  - Set up preffs
  - set shortest path (og number)
  - Multi exit discim number

BGP Set up
  - as number to bgp number
    - each router has its own as
  - internal routes can be shared with bgp
