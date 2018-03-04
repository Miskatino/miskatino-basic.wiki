# Testing addr+W sending on bitbang i2c (pins 10=sda, 11=scl)

    30 pin 10;-1
    40 pin 11;-1
    50 print "Addr:"
    60 input d
    65 d=d*2
    70 pin 10;0
    75 pin 11;0
    80 i=8
    85 pin 10;-(d/128)
    87 pin 11;-1
    89 pin 11;0
    91 d=(d*2)%256
    92 i=i-1
    93 if i>0; goto 85
    95 pin 10;-1
    97 pin 11;-1
    99 print "ack="; pin(10)
    100 pin 11;0
    102 pin 11;-1
    104 pin 10;-1
    110 end
