## Comparing Z values

### 60s segemnts, 1 hour analysis, z 99.5%:
![image](https://user-images.githubusercontent.com/6226719/37652887-49c1795a-2c3d-11e8-8c1d-205058c7aa3a.png)
### Segments, 1 hour analysis, z 99 & 99.5%:
Pairs of images, first is z = 99% and second is z = 99.5%

**120s**

![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_120-2.567.png)
![image](https://user-images.githubusercontent.com/6226719/37652957-832834cc-2c3d-11e8-8f89-2637100310a9.png)

**180s**

![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_180-2.567.png)
![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_180-2.807.png)

**240s**

![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_240-2.567.png)
![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_240-2.807.png)

**300s**

![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_300-2.567.png)
![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_300-2.807.png)

### Overview
It seems that removing points exceeding the 99.5% z values is the best option.
99% seems to risk errors in segments (seen as missing segments here), while giving no obvious accuracy boost.

# Comparing Segment sizes
Listed from lowest to highest: {60 120 180 240 300}.
At 120 seconds, the breaks between segments are significantly shorter, then at 180 seconds, the paths are noticeably smoother... but for longer segments, there are no clear benefits.
As smaller segments have better processing time, 180 seconds seems the ideal choice, as this is the lowest value with noticeable improvements.

Through all segment lengths, the breaks between segments are an issue... 
This can be taken care of by hopefully overlapping segments.
Some testing will have to be done to find the ideal overlap values.

**60** ![image](https://user-images.githubusercontent.com/6226719/37652887-49c1795a-2c3d-11e8-8c1d-205058c7aa3a.png)

**120** ![image](https://user-images.githubusercontent.com/6226719/37652957-832834cc-2c3d-11e8-8f89-2637100310a9.png)

**180** ![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_180-2.807.png)

**240** ![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_240-2.807.png) 

**300** ![image](https://github.com/JeroHub/Doe_je_best_op_school/blob/master/Testing/Testing_300-2.807.png)

# Comparing overlap
