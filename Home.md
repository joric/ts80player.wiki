Welcome to the ts80player wiki!

## Issues

I can only use A6 pin for the TS80 soldering tip.

There's no high quality sound so far, the only sound I'm getting is by bitbanging L2 pin (A6).

I'm supposed to get complimentary outputs on CH1 and CH1N. Those pins are usually hardcoded.

CH1 and CH1N [ought to be](https://community.st.com/s/question/0D50X00009XkeAvSAJ/stm32f407-tim1ch1n-not-working-as-pwm-in-complementary-mode) either PE8-PE9 combination and after that PA8-PB13.

See https://www.aimagin.com/learn/index.php?title=Advanced_Timer/PWM

DAC pins (DAC is not used in this code) are [hardcoded](http://embedded-lab.com/blog/stm32-digital-analogue-converter-dac/) as well (PA4 and PA5 respectively).

Really have no idea if they could be redefined to A6, need more testing.

Got it playing. Figures the right pin is A8.

Got the right pin, had to move to TIM3_CH1 and DMA_Channel6 to get A6.