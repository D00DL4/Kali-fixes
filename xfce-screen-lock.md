<div align="center">

<img src="https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExZzhiank2NmN2bTlwY3NjcXFuN2Z2N3J2Z3podHUwNHVjdHFqanNtdSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/Euhh5d8L4kdb2HxvE1/giphy.gif" alt="banner" />

<br>

`ver 1.0  ✦  kali-fixes  ✦  xfce screen lock notes  ✦  last update: 29/12/26`

</div>

<table>
  <tr>
    <td width="24%" valign="top">

**♡ nav**
- [why](#why-tho)
- [1. screensaver](#1-xfce4-screensaver)
- [2. light locker](#2-light-locker)
- [3. power](#3-power-mgr)
- [4. x11 dpms](#4-x11--dpms)
- [debug](#debug)

<br>

**☆ info**
- os: kali linux
- de: xfce
- mood: annoyed
- status: fixed

<br>

**✓ to do**
- [x] stop screen locking
- [ ] stop breaking kali
- [ ] buy ssd maybe
- [ ] play roblox

    </td>
    <td width="76%" valign="top">

### <a name="why-tho"></a>welcome to my suffering

so basically kali xfce has like 3 different things trying to lock my screen every 5 seconds even after i turned off power manager stuff,, felt like my monitor was getting hit with za warudo every time i went to grab water so im dumping the fix here before i reinstall kali again and forget everything

`☆.｡.:*･ﾟ☆.｡.:*･ﾟ☆.｡.:*･ﾟ☆.｡.:*･ﾟ☆`

### <a name="1-xfce4-screensaver"></a>1. xfce4-screensaver
this is the main culprit lol either go to `settings -> screensaver` and uncheck everything or just throw this in terminal

```bash
xfconf-query -c xfce4-screensaver -p /lock/enabled -s false
xfconf-query -c xfce4-screensaver -p /saver/enabled -s false
```

### <a name="2-light-locker"></a>2. light locker
if it still locks check `settings -> session and startup -> application autostart` and uncheck **screen locker / light locker** (or just run `light-locker-settings` and turn it off)

### <a name="3-power-mgr"></a>3. power mgr
open power manager -> security tab -> uncheck `lock screen when system is going to sleep` and turn off display blanking if you dont want a black screen staring back at you

### <a name="4-x11--dpms"></a>4. x11 / dpms
even with everything off x11 still turns the screen black by itself so run this:

```bash
xset s off -dpms
```

if that fixes it drop `xset s off -dpms` inside `session and startup -> application autostart` so it runs on every boot

    </td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td width="60%" valign="top">

**update log**
`29/12/26`
finally wrote this down cuz i was losing my mind having to retype my password every time i blinked,, gonna keep dumping random kali fixes in this repo whenever something breaks

    </td>
    <td width="40%" valign="top">

**<a name="debug"></a>debug**
```bash
ps aux | grep -E "screensaver|light-locker|xscreensaver"
```
whoever shows up here is the snitch

    </td>
  </tr>
</table>

<div align="center">

<sub>`✦ made for myself so i dont lose my mind  ✦  stop touching config files at 3am ✦`</sub>

</div>
