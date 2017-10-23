ref.: https://users.soe.ucsc.edu/~rph/class/ce202f98/whetstone.c

### 1. Obtain code
```
~$ git clone https://github.com/iamljs/Whetstone_BBB.git
...
```

### 2. Build code
```
~$ cd Whetstone_BBB/
~/Whetstone_BBB$ gcc -O2 -march=armv7-a -mtune=cortex-a8 -mfpu=neon -o whetstone whetstone.c -lm
...
```

### 3. Run
```
~/Whetstone_BBB$ ./whetstone 500000

Loops: 500000, Iterations: 1, Duration: 91 sec.
C Converted Double Precision Whetstones: 549.5 MIPS
```
