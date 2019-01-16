# A users guide to i2c modules/devices

Prepared by okyeron, scanner_darkly and justmat

A growing number of devices are making use of the i2c protocol, so here's a simplified users guide to help monome/modular/music people navigate this sometimes confusing space.

## what is i2c

i2c is a communication protocol - it's a way for devices to talk to each other, like MIDI or USB.

Some wikipedia for reference: i2c "is a synchronous, multi-master, multi-slave, packet switched, single-ended, serial computer bus invented in 1982." "A particular strength of i2c is the capability of a microcontroller to control a network of device chips with just two general-purpose I/O pins and software."

In the Monome/Teletype i2c ecosystem (where it's sometimes also referred to as "ii"), i2c provides a convenient way to send commands/data between modules. In some situations reducing what could be many patch-cable connections down to a single i2c cable hidden behind the module. For example, the [ER-301](http://wiki.orthogonaldevices.com/index.php/ER-301/Teletype_Integration) can accept i2c commands on 100 different ports - so that's 100 cv and 100 trigger controls over one cable!

## how does it work

To be really simplistic - the i2c bus consists of 3 lines - ground (GND), data (SDA) and clock (SCL). The data and clock lines are "pulled high" via pull-up resistors. Communication happens by pulling the lines low. What this means is that the i2c bus needs two things to operate: pull-up resistors and a power source. Teletype includes both, but depending on your set up, or if you don't have a teletype you might need some additional hardware - see the hardware section below for more details.

i2c specs define devices as either master or slave. However, since those terms are somewhat problematic, the Monome/Teletype i2c community uses the terms __Leader__ and __Follower__ are used instead.

## leader / follower

A leader is a device that initiates communication. A follower is a device that only responds when it gets a request from a leader. Typically this means a device that controls other devices (such as Teletype) will be the leader, and the devices it controls will be followers. Every setup should have at least one leader.

Questions:  
* How do you define which module is leader?  
* What happens if there are multiple leaders?  
* Do I need to do anything to make a module a follower?



## what devices support i2c

```
as leader:
teletype
polyearthsea
16n faderbank

as follower:
white whale / original
white whale / orca
white whale / kria
meadowphysics
earthsea
ansible / levels
ansible / cycles
ansible / meadowphysics
ansible / kria
ansible / earthsea
ansible / tt expander (up to 4 devices)
ansible / midi
telex txo (up to 8 devices)
telex txi (up to 8 devices)
just friends
w/ (up to 4 devices)**
er-301 (up to 3 devices)
matrixarchate (up to 3 devices)
crow 
polyearthsea*

* polyearthsea (on ansible, white whale, earthsea, or meadowphysics) responds to i2c

** all w/ currently have the same i2c address, and all will all respond to every command if using more than one.

```

## what hardware do i need?

At least 2 modules/devices that support i2c and one that supports being a leader (see above).

### examples:

## do I need a powered busboard?

Some i2c devices provide power/voltage to the i2c bus and others do not. Teletype is the only monome module that directly provides power to the i2c bus. So if you're using other modules aside from Teletype, then you will need an external power source to make the i2c bus work.

To make this easier for users, "powered busboard" expanders have been made to help - also providing additional i2c connectors. These busboards take power from the eurorack rack power supply and add 3.3v to the i2c bus.


The [Teletype busboard](https://llllllll.co/t/teletype-busboard/9579) attaches directly to the back of the TT module. Other variations [attach to anisible](https://llllllll.co/t/polyphonic-earthsea-for-trilogy-ansible-and-er-301-just-friends-txo/17348/114) or can sit in the back of your case ([tt-busboard-jr](https://github.com/okyeron/tt-busboard-jr)).

In some situations with many devices, a set of "pull-up" resistors are needed to help stabilize the i2c bus. Most of the powered busboards made by this community include 2.2K pull-ups. Unless you have a complicated setup, you probably won't need to worry too much about this.

If you're using Teletype with just one or two other modules, you probably do not need a powered busboard. A [non-powered expander](https://llllllll.co/t/ii-bus-board/4911) will do just fine.

Busboards:  
* [Teletype busboard](https://llllllll.co/t/teletype-busboard/9579)  
* [ansible powered busboard](https://llllllll.co/t/polyphonic-earthsea-for-trilogy-ansible-and-er-301-just-friends-txo/17348/114)  
* [tt-busboard-jr](https://github.com/okyeron/tt-busboard-jr)  
* [ii busboard](https://llllllll.co/t/ii-bus-board/4911) (non-powered)



## cables

https://llllllll.co/t/diy-i2c-cables/12833  
https://llllllll.co/t/source-for-tt-i2c-cable/9393  
https://llllllll.co/t/i2c-cable-purchase-advice/8154/7  
https://llllllll.co/t/i2c-cable-newbie-question/11051  


## Reference links:
https://llllllll.co/t/i2c-questions-discussions/13624

https://llllllll.co/t/teletype-i2c-protocol/13642 (development)

https://forum.orthogonaldevices.com/t/nerdseq-i2c-er-301/2260/30 (ER-301/NerdSeq)


https://llllllll.co/t/telex-teletype-expanders/1379/476 (Telex)