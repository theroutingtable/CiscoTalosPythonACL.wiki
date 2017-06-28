Welcome to the CiscoTalosPythonACL wiki!

The goal of this project is to take the following list of IP addresses (http://talosintel.com/feeds/ip-filter.blf), convert it to an ACL, and apply it to a specified interface. The end goal of the script would be the following timeline each night (at a specified time) to complete the following:

1. Remove ACL from outside interface of router
       - "Device(config-if)# no ip access-group BLACKLIST in"
2. Run the python script to pull the new list of IP addresses, convert it to access list, check for changes, and 
   apply any needed revisions.
3. Once the ACL has any needed modifications, re-apply it to the interface:
       -  "Device(config-if)# ip access-group BLACKLIST in"
4. Enjoy Cisco Talos powered, basic frontline protection, updated daily.
