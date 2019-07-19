Welcome to the PmodICSIF wiki!

# Next update

* Change signal level converter to SN74LVC1T45DBVR to be more simple circuit. It also changing duplex to half (on Pmod connector).
* Move ICS signal protection (pull up and zener diode) near ICS connectors.
* Change SMD resistors and capacitors from 1206 size to 0805 size.
* Add pull-up on Pmod side signal.
* Add mount holes
* Change foot print of C3, D4 and D5.

# which is better ideas?

## Half duplex or Full duplex

Change to half duplex on Pmod connector and make four independent ICS ports or keep full duplex (easy for FPGA side) and two independent ICS ports.

I think four ICS ports makes long board. It is weak mechanically.

## Where 7805 put on

Move 7805 to another board and distribute multiple ICS interface board. In other words, remove 7805 and add +5V (ICS signal power source) connector. Or keep 7805.
