# Messages sent to patches

## NUI OSC messages received using /nui prex
encoder num value
button  num value

(reply from sk/deviceInfo, see below)

numencoders value

numbuttons value

## SidekickOSC messages received using /sk prefix
stop

start

stopPatch

update

powerOff

activateItem

# Messages you can send to sidekick

## NUI messages , prefix /nui : NuiDevice.h is ultimate guide ;)

displayPaint (must be sent for display to be rendered

displayClear

gClear -  clr

gSetPixel -  clr,  x,  y

gFillArea -  clr,  x,  y,  w,  h

gCircle -  clr,  x,  y,  r

gFilledCircle -  clr,  x,  y,  r

gLine -  clr,  x1,  y1,  x2,  y2

gRectangle -  clr,  x,  y,  w,  h

gInvert

gText -  clr,  x,  y, str

gWaveform -  clr, wave (osc blob) 128 values 0..64

gInvertArea -  x,  y,  w,  h

gPng -  x,  y, filename

textLine -  clr,  line, col,  str

invertLine -  line

clearLine-  clr,  line

## Sidekick messages - prefix /sk

activate

deviceInfo
