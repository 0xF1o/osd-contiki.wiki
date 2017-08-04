## Active Branches
### [rgb-blink](https://github.com/piccaso/osd-contiki/tree/rgb-blink) : [master](https://github.com/piccaso/osd-contiki/tree/master)

* button sensor corrections
* /led/RGB: blink mode (delay, times)
* radio always on  

### [rgb-blink-rebase-2017-02-11](https://github.com/piccaso/osd-contiki/tree/rgb-blink-rebase-2017-02-11)
* [rgb-blink](https://github.com/piccaso/osd-contiki/tree/rgb-blink) rebased on newer master (11.02.2017)
* /s/led: blink mode

### [hoax-buzzer](https://github.com/piccaso/osd-contiki/tree/hoax-buzzer)
* setup for [HoaxBuzzer](https://github.com/piccaso/HoaxBuzzer)
* /s/led: use all leds if led == -1

### [feature/powersave](https://github.com/piccaso/osd-contiki/tree/feature/powersave) : [rgb-blink-rebase-2017-02-11](https://github.com/piccaso/osd-contiki/tree/rgb-blink-rebase-2017-02-11)
* go to low power mode after some time - **DEFUNCT/WIP**!

## Old Branches
### [demopi](https://github.com/piccaso/osd-contiki/tree/demopi) : [osd](https://github.com/piccaso/osd-contiki/tree/osd)
* button sensor corrections
* /s/led: blink mode
* demo setup on a [different channel](http://osdwiki.open-entry.com/doku.php/de:tutorials:kanaele)

## Testing
The standard [OpenTrigger](https://opentrigger.com) setup does not do/need ipv6 routing, if you dont want to set it up you can expose a button to the ipv4 network with socat.
```sh
socat UDP4-LISTEN:5683,fork UDP6:[aaaa::221:2eff:ff00:5caf]:5683
```
and use tools like [Copper (Cu)](https://addons.mozilla.org/de/firefox/addon/copper-270430/)

## Related
* [Build container (Docker)](https://github.com/piccaso/docker-opentrigger-osd-contiki-buildenv/wiki)
* [OpenTrigger.com](http://opentrigger.com/)  
* [OpenTrigger Gitbook](https://acolono.gitbooks.io/opentrigger/content/)  
