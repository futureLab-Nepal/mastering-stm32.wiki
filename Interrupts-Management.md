In this part, we will toggle the Green User Led on User Button press using interrupt in the user button.

Note:
All GPIOs are mapped to an EXTIx of the microcontroller. GPIOs PA0-PH0 are mapped to EXTI0, similarly PA1-PH1 are mapped to EXT1.... PA15-PB15 are mapped to EXT15. But EXTI10-15 are combined to a single interrupt handler and similarly EXTI9-5 are combined to a single interrupt handler.