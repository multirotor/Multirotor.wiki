    #include "pwmout.h"
    int main(void)
    {
         PwmOut MotorA(TIM3, TIM_OC1, GPIOA, GPIO6, 50, 2000);
         while(1)
         {
              MotorA.set(1500);
         }
    }