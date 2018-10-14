# Debouncing circuit for speed sensors

Since encoders produced a bouncing phenomenon in their output. A debouncing circuit was designed to solve this issue.

The solution is a simple RC low pass circuit: as shown below:

Where the fc = (1/2)pi*RC = 1.385 Hz, R=100 Ohms and C=2.2uF

meaning all values above this frequency will get attenuated.