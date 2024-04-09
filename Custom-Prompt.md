## How to use command "_**CUSTOM_PROMPT**_"

1. RUN SOCKETEXPLODEv2

2. Type in console with this CUSTOM_PROMPT

3. If you see PROMPT? it mean you type correct

4. Put any Text or Letter for make own Prompt ( **We have effect format for more prompt own** )

*  MY PROMPT
   * SXPv2 22:10 ~

     `::BOLD::::FC_76::S::FC_77::X::FC_78::P::FC_79::v::FC_80::2::RESET:: ::UNDERLINE::::FC_196::::HOUR::::RESET::::FC_255:::::FC_197::::UNDERLINE::::MIN::::RESET:: ::FC_255::~ ::ITALIC::::FC_198::`
   * SOCKETEXPLODE ~

       `::FG_76::SOCKET::FG_77::EXPLODE ::FG_255::~ ::FG_196::`

## Availability Text Format for effect!

* `TIME FORMAT`
   * `DATE TIME`
      * ::YEAR:: OUTPUT=2024,2023,2022...
      * ::MONTH:: OUTPUT=APR
      * ::WEEK:: OUTPUT=Tue
      * ::DAY:: OUTPUT=01,02,03...
      * ::DATE:: OUTPUT=Tue Apr  9 21:57:59 2024
   * `TIME`
      * ::TIME:: OUTPUT=10:01:00
      * ::HOUR:: OUTPUT=10
      * ::MIN:: OUTPUT=01
      * ::SEC:: OUTPUT=00

* `RESET`
  * ::RESET:: OUTPUT=\x1b[0m

* `EFFECT FORE TEXT`
  * ::BOLD:: OUTPUT=**HI**
  * ::DIM::
  * ::FAINT::
  * ::UNDERLINE::
  * ::STRIKETHROUGH::
  * ::ITALIC:: OUTPUT=_HI_

* `COLOR TEXT`
  * `BACKGROUND COLOR`
    * ::BG_<0-255>:: OUTPUT=\x1b[48;5;196m
  * `FOREGROUND COLOR`
    * ::FG_<0-255>:: OUTPUT=\x1b[38;5;196m

## DOCMENT ABOUT COLOR 256 ( `available` )
![COLOR 256](https://i.stack.imgur.com/L6yhm.png)