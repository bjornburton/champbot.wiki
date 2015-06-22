Reversible drill chucks are secured by conventional 3/8"-24 threads and by a left-hand threaded T-25 Torx screw.
Actually, I now seem to recall that's how they are from a drill I worked on once.

It seems that in the RC world, male is female and female is male. In my case, I ordered female (socket) Futaba-style connectors and I received male (pin) connectors. Before complaining, I googled it and found that RC genders are backward on servos!---so very strange. So I ordered rc-male and received the female (socket) that I needed. Now we have harnesses that plug onto the male pins of the receiver---and some extra male (pin) plugs that may come in handy. 

On RC branding:
The Kyosho Perfex KT-1 remote is a private labelled Futaba T2DR
The Kyosho Perfex KR-1N receiver is a private labelled Futaba P-R132JE/27
They are still in production and go for $45 kitted with two S3003 servos.

In an ATmega, at least, it's not the generated interrupt that really wakes it from idle, it's having to call an ISR. If an ISR is not set for the vector, even an empty one, it wont step past the sleep instruction. This is covered in the datasheet (10.1 Sleep Modes...executes the interrupt routine, and resumes execution from the
instruction following SLEEP.)

 