# Blue Agent Action Mapping

## Monitor
Monitor collects events on hosts and informs the Blue Agent. Events are limited to Network Connection events and Process Creation events.

## Analyse
Analyse checks for the occurance of malware, in the form of a file, on a single specified host.

## DeployDecoy
DeployDecoy creates a decoy service on the specified host, reminiscent of a honeypot.



## Remove

Remove results in a red user level shell being removed from the target host.

## Restore
Restore reimages a host, removing all malicious activity. Any files altered by the Red Agent will be restored to their previous state.



## ControlTraffic
ControlTraffic can make block and allow firewall rules to cut off parts of the network.
