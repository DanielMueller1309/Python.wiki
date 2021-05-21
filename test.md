```mermaid
graph TD
%%raume
subgraph Kabuff[Abstellkammer]
  subgraph Router[MikroTik RouterBOARD RB4011iGS+RM]
    router_sfp1(sfp1)
    router_eth10(eth10)
    router_eth1(eth1)
    router_eth2(eth2)
    router_eth3(eth3)
    router_eth4(eth4)
    router_eth5(eth5)
    router_eth6(eth6)
    router_eth7(eth7)
    router_eth8(eth8)
    router_eth9(eth9)
  end

  subgraph switch[CRS309-1G-8S+IN]
    switch1_sfp1(sfp1)
    switch1_sfp2(sfp2)
    switch1_sfp3(sfp3)
    switch1_sfp4(sfp4)
    switch1_sfp5(sfp5)
    switch1_sfp6(sfp6)
    switch1_sfp7(sfp7)
    switch1_sfp8(sfp8)
    switch1_eth1(eth1)
  end

  subgraph pve2[pve2]
    pve2_eth3(eth3)
    pve2_eth1(eth1)
    pve2_ipmi(ipmi)
    pve2_pci1(eth4-10G)
  end

  subgraph pve3[pve3]
    pve3_eth1(eth1)
    pve3_usb1(usb1)
  end

  subgraph pve4[pve4]
    pve4_eth1(eth1)
    pve4_usb1(usb1)
  end
end


%%name
subgraph Wohnzimmer[Wohnzimmer]
  Modem(Vigor 130)
  TAE
end

%%name
subgraph Flur[Flur]
  subgraph ap[CapAC]
    ap_eth2(eth2)
    ap_eth1(eth1)
    ap_wlan1(WLAN_clients/VLAN100)
    ap_wlan2(WLAN_gäste/VLAN300)
  end
end

%%name
subgraph Arbeitszimmer[Arbeitszimmer]
  subgraph switch2[Switch2]
    switch2_eth1(eth1)
    switch2_eth2(eth2)
    switch2_eth3(eth3)
    switch2_eth4(eth4)
    switch2_eth5(eth5)

  end
end



%% verbindungen
TAE-->Modem-->router_eth1
router_sfp1--AOC_TRUNK100/200/300-->switch1_sfp1
switch1_sfp2--Kupfer_TRUNK100/200/300-->switch2_eth1


router_eth10--PoE_TRUNK100/200/300-->ap_eth1
ap_eth1-->ap_wlan1
ap_eth1-->ap_wlan2



pve2_pci1--10G_VLAN200-->switch1_sfp5
pve2_ipmi--1G_VLAN200-->switch1_sfp6
pve3_usb1(usb1)--VLAN200-->switch1_sfp8
pve4_usb1(usb1)--VLAN200-->switch1_sfp7


switch2_eth4--VLAN200-->pc1(Privat PC)
switch2_eth2--VLAN300-->pc2(Arbeits PC)
switch2_eth3--VLAN200-->pc3(Scanner)

```
