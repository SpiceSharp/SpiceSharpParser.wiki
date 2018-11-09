# Syntax
Examples:

R1 1 0 10

R1 1 0 myresistor L=10u W=2u\
.MODEL myresistor R RSH=0.1 defw=2u

R1 1 0 myresistor L=10u\
.MODEL myresistor R RSH=0.1 defw=2u

R1 1 0 myresistor 0.5\
.MODEL myresistor R RSH=0.1 defw=2u

R1 1 0 10 TC = 0,0.01
