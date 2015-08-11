To control a speed controller we create a PwmOut-object. Right now it supports the use of timers 3-5 of which each has 4 channels. This makes it possible to have 12 speed controllers connected and individually controlled simultaneously. It takes the following parameters:

`PwmOut(uint32_t timer, enum tim_oc_id channel, uint32_t port, uint16_t gpio_pin, uint32_t frequency, uint16_t duty_cycle_ms)`

Where:

`timer` - The timer of the Cortex M4 CPU that should be used. Timer 3-5 are supported. Timer 3 is used in our example.  
`channel` - The output channel ascossiated with the given timer. Channel 1 in our case (TIM_OC1)  
`port` - The GPIO-port where our output-pin is located. GPIOA in our example.  
`gpio_pin` - The GPIO-pin that is connected to the timer output channel. GPIO6 in our case.  
`frequency` - The frequency in hertz. 50 Hz in our example.  
`duty_cycle_ms` - The on duty cycle in microseconds. 1000 (0% Throttle) in our case.  

    #include "pwmout.h"
    int main(void)
    {
         PwmOut MotorA(TIM3, TIM_OC1, GPIOA, GPIO6, 50, 1000);
         PwmOut MotorB(TIM3, TIM_OC2, GPIOA, GPIO7, 50, 1000);
         PwmOut MotorC(TIM3, TIM_OC3, GPIOB, GPIO0, 50, 1000);
         PwmOut MotorD(TIM4, TIM_OC1, GPIOB, GPIO6, 50, 1000);
         PwmOut MotorE(TIM5, TIM_OC1, GPIOA, GPIO0, 50, 1000);
         while(1)
         {
              MotorA.set(1100); /* 10% Throttle */
              MotorB.set(1200); /* 20% Throttle */
              MotorC.set(1300); /* 30% Throttle */
              MotorD.set(1400); /* 40% Throttle */
              MotorE.set(1500); /* 50% Throttle */
         }
    }

Two methods are available to interface the speed controller:

`void set(uint16_t value)` - Sets the duty cycle in microseconds.

`uint16_t get() const` - Gets the last set duty cycle in microseconds.