# A users guide to i2c modules/devices

Prepared by okyeron, scanner_darkly and justmat

A growing number of devices are making use of the i2c protocol, so here's a simplified users guide to help monome/modular/music people navigate this sometimes confusing space.

## what is i2c

i2c is a communication protocol - it's a way for devices to talk to each other, like MIDI or USB.

Some [wikipedia](https://en.wikipedia.org/wiki/I²C) for reference: i2c "is a synchronous, multi-master, multi-slave, packet switched, single-ended, serial computer bus invented in 1982." "A particular strength of i2c is the capability of a microcontroller to control a network of device chips with just two general-purpose I/O pins and software."

In the Monome/Teletype i2c ecosystem (where it's sometimes also referred to as "ii"), i2c provides a convenient way to send commands/data between modules. In some situations reducing what could be many patch-cable connections down to a single i2c cable hidden behind the module. For example, the [ER-301](http://wiki.orthogonaldevices.com/index.php/ER-301/Teletype_Integration) can accept i2c commands on 100 different ports - so that's 100 cv and 100 trigger controls over one cable!

## how does it work

To be really simplistic - the i2c bus consists of 3 lines - ground (GND), data (SDA) and clock (SCL). The data and clock lines are "pulled high" via pull-up resistors. Communication happens by pulling the lines low. What this means is that the i2c bus needs two things to operate: pull-up resistors and a power source. Teletype includes both, but depending on your set up, or if you don't have a Teletype you might need some additional hardware - see the [hardware](#hardware) section below for more details.

i2c specs define devices as either master or slave. However, since those terms are somewhat problematic, the Monome/Teletype i2c community uses the terms __Leader__ and __Follower__ are used instead.

## leader / follower

A leader is a device that initiates communication. A follower is a device that only responds when it gets a request from a leader. Typically this means a device that controls other devices (such as Teletype) will be the leader, and the devices it controls will be followers. Every setup should have at least one leader.

A leader typically sends commands and data to followers, but in some cases it can also get data _from _followers. A communication in this case is still initiated by the leader asking a follower to send the data it needs. When the follower receives the request it will respond by sending the data.

Questions:  
* How do you define which module is leader?  

This is defined by the firmware. Most firmwares have a fixed role (Teletype is always a leader, for instance). Some firmwares have 2 different versions, one where it works as a leader and one where it works as a follower (16n faderbank). Polyearthsea is the only firmware right now that can be switched between leader/follower at any time.

* Can a device be a leader AND a follower?

The specification does allow this but this is currently not supported by any of the devices within the monome ecosystem (Polyearthsea can switch between being a leader and a follower but doesn't support being both at the same time).

* What happens if there are multiple leaders?  

Typically there should only be one leader in any i2c setup. The specification supports multi leader setups, however it's not currently officially supported by the monome ecosystem. In practice it should be okay to have multiple leaders as long as they don't use i2c at the same time. There are even reports of some setups working with multiple leaders sending at the same time (even to the same follower!) but be aware that this might cause freezing which would require a power cycle (it should not cause any physical damage however).

* Do I need to do anything to make a module a follower?

No! If it's running a firmware that works as a follower that's all you need. The only thing you might need to configure is the address.

Modules like the ER-301 may need some [configuration](http://wiki.orthogonaldevices.com/index.php/ER-301/Teletype_Integration) to assign ports, etc.

* How do followers know a leader is talking to them?

Each firmware uses its own address, so when Teletype sends a command to meadowphysics it will send it to the address assigned to meadowphysics firmware. These addresses are chosen by developers who make sure each firmware gets a unique address. What happens when there are multiple devices connected all running the same firmware? An example of that would be a setup with 4 Telexo modules for instance. In this scenario you can give each Telexo a unique address by setting jumpers on the back of the module. 

What happens if you connect 2 devices running the same firmware that doesn't support choosing a different address, like Just Friends or W/? The chances are they will both respond.

## what devices support i2c

```
monome teletype
monome white whale
monome meadowphysics
monome earthsea
monome ansible
bpcmusic telexo
bpcmusic telexi
orthogonal devices er-301
mannequins just friends
mannequins w/
sssrlabs matrixarchate
16n faderbank

confirmed planned:
crow

possibly:
intellijel tetrapad
xor electronics nerdseq
```

## what firmwares support i2c

```
as leader:
teletype

as follower:
white whale
orca
kria
meadowphysics
earthsea
ansible (all apps, can also be used as a teletype expander with up to 4 devices)
telex txo (up to 8 devices)
telex txi (up to 8 devices)
just friends
w/
er-301 (up to 3 devices)
matrixarchate (up to 3 devices)

as either leader or follower:
polyearthsea (can switch dynamically)
16n faderbank (2 different firmware versions)
```

## what <a name="hardware">hardware</a> do i need?

At least 2 modules/devices that support i2c and one that supports being a leader (see above).

### examples:

## do I need a powered busboard?

Some i2c devices provide power/voltage (and pull-up resistors) to the i2c bus and others do not. Teletype is the only monome module that directly provides power to the i2c bus. So if you're using other modules aside from Teletype, then you will need an external power source to make the i2c bus work.

To make this easier for users, "powered busboard" expanders have been made to help - which also provide additional i2c connectors. These busboards take power from the eurorack rack power supply and add 3.3v to the i2c bus.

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