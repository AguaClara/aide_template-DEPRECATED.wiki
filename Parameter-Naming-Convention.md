Hello, welcome to Template parameter naming convention. This is the page where you will learn about how to name parameters and have it engrained in your brain forever. :)

| Parameter Name | Units| Description| Additional Notes|
|:---:|:---:|:---:|:---:|
|a_ |degrees| angle of ___||
|n_ |no units| number of ___||
|b_ |m| distance between ___||
|h_ |m| height of ___| vertical length of object|
|L_ |m| Length of ___| Lower case L (l) is cannot be distinguished from uppercase i (I), so we use capital L|
|w_ |m| width of ____||
|t_ |m| thickness of ____||
|d_ |m| diameter of ___||



## Naming Pipe Parameters

| Parameter Name | Units     |     Description     | Additional Notes |
|----------------|:---------:|:-------------------:|:----------------:|
|sdr             |no units   |standard dimensional ratio| od/thickness of pipe|
|od              |m          | outer diameter      | |
|L_pipe |m          |length of pipe       |Lowercase L (l) is cannot be distinguished from uppercase i (I), so we use capital L |
|oal_            |m          |overall length       |usually used for tees and elbows|

## Private Variables

|Symbol | Description| Example|
|:--:|:--:|:--:|
|_| used in front of a parameter name to indicate to AIDE Design this variable should not be altered. This is normally used for math equations| _L_wall : L_pipe_1 - L_pipe_2
