# Hotkeys Binding
Lunar Plugin supports key binding - assigning hot keys to commands and commands chains.  
**Note:** Only works in the Game View and Scene View.

## Binding A Key
Usage:
```
bind <shortcut> [<command>]
```
Example:
```
> bind v cvarlist
```
Focus Scene View and press `v`:
```
  c_bool 0
  c_float 10
  c_int 10
  c_string "Some string"
  c_vector2 "0 0"
  c_vector3 "0 0 0"
  c_vector4 "0 0 0 0"
```
## List of supported keys
```
0               end             joy11           leftparen       plus
1               equals          joy12           leftshift       print
2               escape          joy13           leftwindows     q
3               exclaim         joy14           less            question
4               f               joy15           m               quote
5               f1              joy16           menu            r
6               f10             joy17           minus           return
7               f11             joy18           mouse0          right
8               f12             joy19           mouse1          rightalt
9               f13             joy2            mouse2          rightapple
a               f14             joy3            mouse3          rightbracket
altgr           f15             joy4            mouse4          rightcommand
ampersand       f2              joy5            mouse5          rightcontrol
asterisk        f3              joy6            mouse6          rightparen
at              f4              joy7            n               rightshift
b               f5              joy8            num0            rightwindows
backquote       f6              joy9            num1            s
backslash       f7              k               num2            scrolllock
backspace       f8              keypaddivide    num3            semicolon
break           f9              keypadenter     num4            slash
c               g               keypadequals    num5            space
capslock        greater         keypadminus     num6            sysreq
caret           h               keypadmultiply  num7            t
clear           hash            keypadperiod    num8            tab
colon           help            keypadplus      num9            u
comma           home            l               numlock         underscore
d               i               left            o               up
delete          insert          leftalt         p               v
dollar          j               leftapple       pagedown        w
doublequote     joy0            leftbracket     pageup          x
down            joy1            leftcommand     pause           y
e               joy10           leftcontrol     period          z
```
## Checking Current Key Binding
```
> bind v
  bind v cvarlist
```
## Checking All Keys Binding
```
> bindlist
  bind v "cvarlist"
```

## Removing Current Key Binding
```
> unbind v
```
## Removing All Bindings
```
> unbindAll
```
## Binding To A Short Cut
```
> bind ctrl+t "echo 'test'"
> bind ctrl+shift+t "echo 'test'"
> bind cmd+shift+t "echo 'test'"
> bind ctrl+alt+t "echo 'test'"
```
## Binding To A Boolean Config Variable
Set ```boolVar``` to ```true``` when right mouse button is down and set back to ```false``` when button is up:
```
> bind mouse1 +boolVar
```
Set ```boolVar``` to ```false``` when right mouse button is down and set back to ```true``` when button is up:
```
> bind mouse1 -boolVar
```