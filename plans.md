folder with every config for every node
different for pi 3b+ with gateway oder bridge
zero only mesh client

at the beginning of config files comments with location

batsetupripasdf.sh
rc.local
vernemq.conf
vernemq service (and enable reload etc)
dhcp config (dhcp server)
dhcpc.conf deny interfaces (dhcp client)
prometheus
grafana
python mqtt scripts (extra folder)

in every node folder:
install script which copies everything always the same: cp file.conf /path/file.conf (only sometimes sudo)
to the right location
ip adresses preconfigured

script variables for ips or just edit later (easier)