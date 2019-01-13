# A users guide to i2c modules/devices

A growing number of devices are making use of the i2c protocol, so here's a simplified users guide to help monome/modular/music people navigate this sometimes confusing space.

## what is i2c

Some wikipedia for reference: i2c "is a synchronous, multi-master, multi-slave, packet switched, single-ended, serial computer bus invented in 1982." "A particular strength of i2c is the capability of a microcontroller to control a network of device chips with just two general-purpose I/O pins and software."

In the Monome/Teletype i2c ecosystem (where it's sometimes also referred to as "ii"), this system provides a convenient way to send commands/data between modules. In some situations reducing what could be many patch-cable connections down to a single i2c cable hidden behind the module. For example, the [ER-301](http://wiki.orthogonaldevices.com/index.php/ER-301/Teletype_Integration) can accept i2c commands on 100 different ports - so that's 100 cv and 100 trigger controls over one cable!

## how does it work

The i2c bus consists of 3 lines - ground (GND), data (SDA) and clock (SCL). The data and clock lines are "pulled high" which is to say they have a voltage flowing thru them (3.3v). Various command bytes and data are sent along these lines to control other devices.

## what devices support i2c

```
teletype
white whale / original
white whale / orca
white whale / kria
meadowphysics
earthsea
ansible / levels
ansible / cycles
ansible / meadowphysics
ansible / kria
ansible / earthsea (eventually)
ansible / tt expander (up to 4 devices)
ansible / midi
telex txo (up to 8 devices)
telex txi (up to 8 devices)
just friends
w/ (up to 4 devices)
er-301 (up to 3 devices)
faderbank
matrixarchate (up to 3 devices)
crow 

```

## do I need a powered busboard?
Teletype is the only module that directly provides power to the i2c bus.


## leader / follower


Reference links:
https://llllllll.co/t/i2c-questions-discussions/13624

https://llllllll.co/t/teletype-i2c-protocol/13642 (development)

https://forum.orthogonaldevices.com/t/nerdseq-i2c-er-301/2260/30 (ER-301/NerdSeq)

https://llllllll.co/t/teletype-busboard/9579 ((TT Busboards)

https://llllllll.co/t/telex-teletype-expanders/1379/476 (Telex)