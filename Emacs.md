### Swap CTRL on WIN
`grep ctrl /usr/share/X11/xkb/rules/evdev.lst | grep win`<br>
`vi /etc/default/keyboard`<br>
XKBMODEL="pc105"<br>
XKBLAYOUT="us,ru"<br>
XKBVARIANT=","<br>
XKBOPTIONS="grp:alt_shift_toggle,grp_led:scroll,**altwin:ctrl_win**"<br>
BACKSPACE="guess"<br>
`reboot`<br>
