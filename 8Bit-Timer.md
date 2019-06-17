# Architecture
![Block Diagram Timer 0](http://www.arnabkumardas.com/blog/wp-content/uploads/2018/12/image-19.png)
# Modes of Operation
## Normal
### implementation example
[link text]("ALT TEXT")
```C
hal_timer0_enableModule();
hal_timer0_setCompareValueA(128);
hal_timer0_setCompareValueB(0);
hal_timer0_setOutputA(t0_outA_TOGGLE_ON_COMPARE);
hal_timer0_setOutputB(t0_outB_TOGGLE_ON_COMPARE);
hal_timer0_setMode(t0_mode_NORMAL);
hal_timer0_setClockSource(t0_clk_CLK_DIV_8);
```
## PWM, Phase Correct (fixed Top)
```C

```
## CTC
## Fast PWM (fixed Top)
## PWM, Phase Correct (variable Top)
## Fast PWM (variable Top)
# Interrupts
