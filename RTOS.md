# RTOS

RTOS stands for real-time operating system. At some point, your code will get complicated enough to warrant using an RTOS. Here is a helpful way to think about things:

| Software Structure | Complexity |
| -------- | ------- |
| while() loop  | simple |
| RTOS | moderately complex |
| Linux | complex |

## What does an RTOS do?

The default structure of an embedded program is an infinite loop. A RTOS will multi-thread your system, giving you multiple loops to write more complex programs. The RTOS manages shared resources between the loops and makes sure they execute with the proper timing. 

## Helpful Links

Reading: [What is a Real-Time Operating System?](https://www.ibm.com/think/topics/real-time-operating-system)

The specific RTOS that I recommend is freeRTOS. Here is the [freeRTOS documentation](https://www.freertos.org/Documentation/00-Overview). Fun fact: this is an open-source library, the engineer was hired by Amazon, and they pay him to maintain it. 

Video: [Introduction to freeRTOS on ESP32](https://www.youtube.com/watch?v=kP-pP6FEu8I)

Depending on how much you want to know, this [Digikey video series](https://www.youtube.com/watch?v=F321087yYy4&list=PLEBQazB0HUyQ4hAPU1cJED6t3DU0h34bz) covers all of the important topics. 
