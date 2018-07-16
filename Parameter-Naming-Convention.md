## General Naming Convention

| Parameter Name | Units| Description| Additional Notes|
|:---:|:---:|:---:|:---:|
|a_ |degrees| angle of ___||
|b_ |m| distance between ___||
|d_ |m| diameter of ___||
|h_ |m| height of ___| vertical length of object|
|L_ |m| Length of ___| Lower case L (l) is cannot be distinguished from uppercase i (I), so we use capital L|
|n_ |no units| number of ___||
|w_ |m| width of ____||
|t_ |m| thickness of ____||


## Naming Pipe Parameters

When creating a pipe in Fusion 360, every pipe should have these parameters in the parameter list (with the exception of oal_ and t_pipe).  

|Parameter Name |Units |Description |Additional Notes |
|:---:|:---:|:---:|:---:|
|sdr |no units |standard dimensional ratio | od/thickness of pipe |
|od |m |outer diameter | |
|L_ |m |length of |Lowercase L (l) is cannot be distinguished from uppercase i (I), so we use capital L |
|oal_ |m |overall length |usually used for tees and elbows|
|t_pipe|m |Thickness of pipe| t_pipe will always equal to od/sdr. You do not need to make a parameter if you would just like to dimension the thickness to equal od/sdr.|

This is a simple example of what a basic pipe parameter should look like.

![](pipeexample.png)


Here is a more advanced example of a pipe parameter list. This is a CAD of a lfom from the plant entrance tank. As you can see in both images, parameters are described by comments. This is crucial for passing information around since the parameter names cannot fully describe what is getting measured. Comments should be specific and concise as possible and easily understood by anyone (even the non-fusion users).

![](lfom1.png)

## Private Variables

|Symbol | Description| Example|
|:--:|:--:|:--:|
|_| used in front of a parameter name to indicate to AIDE Design this variable should not be altered. This is normally used for math equations| _L_wall : L_pipe_1 - L_pipe_2
