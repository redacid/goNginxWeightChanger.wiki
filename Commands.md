# goNginxWeightChanger

## help
./goNginxWeightChanger -h

## Show parsed configuration file
./goNginxWeightChanger -command showConfig

## Change weight

### With write changes

`./goNginxWeightChanger -command changeWeight -writeWeightChanges yes`

### Preview only

`./goNginxWeightChanger -command changeWeight -writeWeightChanges no`

## Get CPU load from Backends via SNMP

`./goNginxWeightChanger -command snmpGetLoad`

## Get Stats from servers and send it to e-mail

`./goNginxWeightChanger -command getSrvStats -SrvName <hostname>`

## Get Stats from all server and send it to e-mail

`./goNginxWeightChanger -command getStatsAll`

## Execute command on all Backend servers

`./goNginxWeightChanger -command execOnBackends -execCommand <cmd>`

## Execute command on all Frontend servers

`./goNginxWeightChanger -command execOnFrontends -execCommand <cmd>`



