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
-            f1           joy3         num4
,            f10          joy4         num5
.            f11          joy5         num6
/            f12          joy6         num7
;            f13          joy7         num8
[            f14          joy8         num9
\            f15          joy9         numlock
]            f2           k            o
~            f3           kp_divide    p
=            f4           kp_enter     pagedown
0            f5           kp_equals    pageup
1            f6           kp_minus     pause
2            f7           kp_multiply  print
3            f8           kp_period    q
4            f9           kp_plus      r
5            g            l            right
6            h            left         rightalt
7            home         leftalt      rightcmd
8            i            leftcmd      rightctrl
9            insert       leftctrl     rightshift
a            j            leftshift    s
b            joy0         m            scrolllock
backspace    joy1         mouse0       space
break        joy10        mouse1       t
c            joy11        mouse2       tab
capslock     joy12        mouse3       u
d            joy13        mouse4       up
delete       joy14        mouse5       v
down         joy15        mouse6       w
e            joy16        n            x
end          joy17        num0         y
enter        joy18        num1         z
escape       joy19        num2
f            joy2         num3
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