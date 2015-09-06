[[Drill Chucks]]

[[RC Connectors]]


On RC branding:
The Kyosho Perfex KT-1 remote is a private labelled Futaba T2DR
The Kyosho Perfex KR-1N receiver is a private labelled Futaba P-R132JE/27
They are still in production and go for $45 kitted with two S3003 servos.

In an ATmega, at least, it's not the generated interrupt that really wakes it from idle, it's having to call an ISR. If an ISR is not set for the vector, even an empty one, it wont step past the sleep instruction. This is covered in the datasheet (10.1 Sleep Modes...executes the interrupt routine, and resumes execution from the
instruction following SLEEP.)

 