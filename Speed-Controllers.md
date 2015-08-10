To control a speed controller we create a PwmOut-object. It takes the following parameters:

`PwmOut(uint32_t timer, enum tim_oc_id channel, uint32_t port, uint16_t gpio_pin, uint32_t frequency, uint16_t duty_cycle_ms)`

Where:

timer - The timer of the Cortex M4 CPU that should be used. Timer 3 is used in our example.

channel - The output channel ascossiated with the given timer. Channel 1 in our case (TIM_OC1)

port - The GPIO-port where our output-pin is located. GPIOA in our example.

gpio_pin - The GPIO-pin that is connected to the timer output channel. GPIO6 in our case.

frequency - The frequency in hertz. 50 Hz in our example.

duty_cycle_ms - The on duty cycle in microseconds. 2000 in our case.


    #include "pwmout.h"
    int main(void)
    {
         PwmOut MotorA(TIM3, TIM_OC1, GPIOA, GPIO6, 50, 2000);
         while(1)
         {
              MotorA.set(1500);
         }
    }

Two methods are available to interface the speed controller:

`void set(uint16_t value)` - Sets the duty cycle in microseconds.

`uint16_t get() const` - Gets the last set duty cycle in microseconds.

Supported PINs
`
Timer    Channel    PIN    Nucleo PIN
  3         1       PA6        D12
  3         2       PA7        D11
`