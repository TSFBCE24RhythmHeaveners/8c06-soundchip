# The 8C06 Sound Chip
A fantasy sound chip based off the 2A03, but with some improvements.

## Pulse Channels

On the 2A03's duty 3, there stands a 75 pulse that confused spectrums.
```
      --      --      --      --      --      --      --      --


------  ------  ------  ------  ------  ------  ------  ------  
```
On the 8C06's, it's replaced with a 62.5 (inverted version of 37.5) pulse.
```
     ---     ---     ---     ---     ---     ---     ---     ---     ---


-----   -----   -----   -----   -----   -----   -----   -----   
```     
## Bass Channel
On the 2A03's bass channel, you can't use more than a triangle wave.
```
   /\      /\      /\      /\      /\      /\      /\      /\   
  /  \    /  \    /  \    /  \    /  \    /  \    /  \    /  \  
 /    \  /    \  /    \  /    \  /    \  /    \  /    \  /    \ 
/      \/      \/      \/      \/      \/      \/      \/      \
```
On the 8C06's, you can have four volume cycles like the Game Boy.
```
Duty 0:

________________________________________________________________


On duty 0, it's almost silent.
```
```
Duty 1:

  /¯¯\    /¯¯\    /¯¯\    /¯¯\    /¯¯\    /¯¯\    /¯¯\    /¯¯\  
_/    \__/    \__/    \__/    \__/    \__/    \__/    \__/    \_

```
```
Duty 2:
   __      __      __      __      __      __      __      __   
  /  \    /  \    /  \    /  \    /  \    /  \    /  \    /  \  
 /    \  /    \  /    \  /    \  /    \  /    \  /    \  /    \ 
¯      ¯¯      ¯¯      ¯¯      ¯¯      ¯¯      ¯¯      ¯¯      ¯
```
```
Duty 3:
   /\      /\      /\      /\      /\      /\      /\      /\   
  /  \    /  \    /  \    /  \    /  \    /  \    /  \    /  \  
 /    \  /    \  /    \  /    \  /    \  /    \  /    \  /    \ 
/      \/      \/      \/      \/      \/      \/      \/      \
```
On the 2A03, you can only have 16 noise pitches.
On the 8C06, I stole the code from Eulyderg's 5E01 to get 32.
