# 2.1 Establishing Functions
|Sl.No|Function|
|--------|-------------|
|01|Clean the Board|
|02|sense the matter|
|03|Exclusively clean the matter|
|04|hold the board{fix}|
|05|After cleaning the board machine should hold in it's initial position|
|06|Machine will work on battery|
|07|indication of low battery|
|08|process start|
|09|process completion|

# 2.2 Function tree

![Screenshot 2023-11-30 121253](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/ae5da610-e809-4856-8e50-13cfa272efb0)


# 2.3 Function clustering
![Screenshot 2023-11-30 122502](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/2bccff4f-8cdc-48d4-9cdf-6275296f3e53)




# 2.4 Sub sytems Identified
1. Information unit
2. moving unit
3. Indication unit
4. Terminating unit


# 2.5 Establishing Means-Morphological Chart
|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|--------|-----|------|-------|-------|
|Sensing Board Cleaner| infrared sensor![Infrared sensor jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/a71ad4de-ac67-4dab-8780-12a108453225)|Ultroasonic sensor[](![ultrasonic sensor jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/ef4cd98d-a15d-4e20-b303-43d5e24ad9c0))|Colour sensor!(![Color sensor jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/b2cc5f59-8061-427b-88db-e86f1b34c17c))|
|Duster Support| C channel aluminium ![](![c channel aluminium](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/752308cc-a1a7-45e7-abae-56b1a13542f5))|G-channel Aluminium![G channel aluminium jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/c57f2f45-eb22-412e-82d3-e7fac5446722)|L channel aluminium ![L channel aluminium jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/2e6f7093-5071-43e6-a4bc-373107801734)|
|Path for motion of board cleaner|Bicycle Chain![bicycle chain jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/42cf6cd2-ada7-42f1-9054-1b1ecb35b3a1)|Load chain![Load chain jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/a02144df-d180-4ed3-8262-3ea14e9d04ec)|belt drive ![image](https://github.com/B-DIV-2023-2024-ODD/B14/assets/146053831/306cf468-198a-4f5b-958a-16de74c21c44)|
|Clean the board|Wooden duster ![Wooden duster jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/055ff4f3-f4b2-489b-bbbc-9e38e64875d7)|Home made duster ![home made duster](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/dfcb32cc-395e-4e7d-80c6-10efc1c1b234)|Cotton cloth duster ![cotton cloth duster jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/2051c253-77f3-4926-aa92-e6cdb53a4d33)|
|Movement of Board Cleaner|DC motor ![DC motor jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/44b659d0-cdbf-4d8b-8d94-aba3080cfdc5)|Stepper motor ![stepper motor jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/3d427539-ce40-4ef1-a75d-589155cbab85)|Stunt motor ![shunt motor jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/3bad6cce-aa1f-4c45-855e-9de28019b248)|Servo motor![servo motor jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/f42255c8-497f-47af-8e64-b32738847cda)|
|Micro controller of board cleaner|A000005 arduino nano board![A000005 Arduino nano board jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/8d1708d1-c766-43fe-ae60-664c41deec22)|Ardino UNO R3 board![Arduino Uno R3 Board jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/7a88fbf7-0c9a-4802-810f-a4c93ad0e22e)|CNC shield![CNC shield jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/37d72f3f-ba03-4010-83d3-34f70ecb90ea)|
|Micro stepping motor driver|A4988 Driver![A4988 Driver jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/02f2c0bd-fbc2-466a-8fb9-151b14e3df6f)|Robodo L298 driver![robodo L298 driver jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/7753411c-949c-429c-a72a-6cedbc569527)|DRV8825 Stepper Motor driver![DRV8825 Stepper Motor Drive jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/78640766-f0d6-447d-9065-24ca30c85f8f)|
|Operating board cleaner|Infrared wireless remote ![Infrared sensor jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/77742809-b1f4-44c6-8fb2-5319f630271b)|Button connected with wire![Button connected with wire jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/7fbc3164-230a-4aa1-9526-4e45cfcfa559)|
|Process completion indication|Buzzer ![Buzzer jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/810786fc-5278-4652-9b20-4b24afd7c3bf)|LED indicator![LED Indicator jpeg](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/a92e239f-8545-47be-80f9-fe3d2c7519fd)|

# 2.6 Concept Generation
# 2.6.1 Concpet 1

![WhatsApp Image 2023-10-14 at 21 07 57_bc1282cf](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/531f9204-48f3-4bf9-8e3c-7740cc22d05f)


# 2.6.2 Concept 2

![WhatsApp Image 2023-10-14 at 15 14 58_d76045a6](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/6adb6404-d0a0-4c1e-9b83-2a4aa555b363)


# 2.6.3 Concept 3

![WhatsApp Image 2023-10-14 at 21 30 32_752384e7](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/f5b1473f-5538-4056-9616-92cdef8d0a86)



# 2.6.4 Concept 4


![WhatsApp Image 2023-12-05 at 09 01 52_89bbc75c](https://github.com/B-DIV-2023-2024-ODD/B14/assets/145681899/2727059f-a813-4c83-b226-ac8631ac4f06)



