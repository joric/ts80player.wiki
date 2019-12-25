Welcome to the ts80player wiki!

## Issues

There's no high quality sound so far, the only sound I'm getting is by bitbanging L2 pin.
I'm supposed to get complimentary outputs on CH1 and CH1N. Those pins are usually hardcoded (?)
I can only use A6 for the TS80 soldering tip.

CH1 and CH1N [ought to be](https://community.st.com/s/question/0D50X00009XkeAvSAJ/stm32f407-tim1ch1n-not-working-as-pwm-in-complementary-mode) either PE8-PE9 combination and after that PA8-PB13.

See https://www.aimagin.com/learn/index.php?title=Advanced_Timer/PWM

Pin configuration

TIMER|	PWM Channel|	MCU pin
---|---|---
TIM1|Output Ch 1|	A8
TIM1|Output Ch 1N|	B13
TIM1|Output Ch 2|	A9
TIM1|Output Ch 2N|	B14
TIM1|Output Ch 3|	A10
TIM1|Output Ch 3N|	B15
TIM1|Output Ch 4|	A11
TIM8|Output Ch 1|	C6
TIM8|Output Ch 1N|	A7
TIM8|Output Ch 2|	C7
TIM8|Output Ch 2N|	B0
TIM8|Output Ch 3|	C8
TIM8|Output Ch 3N|	B1
TIM8|Output Ch 4|	C9

Really have no idea if they could be redefined to A6, need more testing.