CEM102 Demo - Simple Firmware Demonstration Application
=======================================================

NOTE: If you use this sample application for your own purposes, follow the
      licensing agreement specified in `Software_Use_Agreement.rtf` in the
      home directory of the installed Software Development Kit (SDK).

Overview
--------
This sample project provides a demonstration of how to interface with a CEM102
device from an RSL15 with Sleep Mode. This sample demonstrates the following 
functionality:

 1. Going into and out of NO RETENTION Sleep Mode with GPIO0 as a switch
 
 2. Setting up the connections to a CEM102 device

 3. Initialization of the CEM102 library and device using the standard API

 4. Performing a continuous measurement using the CEM102 device using either
    sensing inputs (WE1/WE2) or analog IO inputs.
 
 5. Sending notifications: the application sends periodic notification of 
    RSL15 battery level, CEM102 battery level, Working Electrode or temperature 
    measured by CEM102, CEM102 VDDA Error, CEM102 DIGITAL Reset, and 
    CEM102 VBAT Threshold Warning to the phone. 
  
 6. Running diagnostics: Application can optionally run diagnostics on CEM102
    to measure the accuracy of the measurements. The diagnostics functionality
    can measure functional accuracy of different hardware modules in CEM102.

Upon boot-up, RSL15 initializes and starts the Bluetooth Low Energy task, and powers up CEM102. 
CEM102 initializes, then starts calibration. During calibration, the reference current is 
measured. Once this is complete, the CEM102 channel is configured and starts a calibration measurement. 
As a last step, channel gain is calculated. Once calibration is finished, CEM102 continuously 
measures the selected input.

When a device initializes, performing calibration can be time-consuming. To optimize 
this process, we now save the calibrated data in persistent storage available in RSL15. 
The sample application checks if the calibrated results are already present in this 
storage area. If they are, the device skips the calibration step, resulting in 
faster boot-up times

When APP_CEM102_FAST_CALIBRATION is set to 1, we can reduce the calibration time by
close to half, compared to what it would take, when set to 0. This is achieved by using
different ORSD settings. By default, this is set to 0. Note: Calibration takes place
only when CalibrationValid API returns false. Otherwise, application would use the
calibrated data saved in the persistent storage area.

By default, the setting APP_MEASURE_ACROSS_IO_INPUTS is set to 0, which means the application
continuously measures the current across the working electrodes. If you change
APP_MEASURE_ACROSS_IO_INPUTS to 1, the application will also periodically measure the voltage
across the IO inputs, in addition to the current measurements. To prevent frequent switching 
between current and voltage measurements, the APP_VOLTAGE_MEASUREMENT_EXPIRY is set to 3 
by default. This means the application will measure the current three times before switching 
to voltage measurements. 

When measuring across IO inputs, the application measures three different voltages: the offset
voltage, followed by voltage at one end of the resistor (that is expected to be connected to IO1),
followed by the VDDA voltage. To get the accurate VDDA and resistor voltages, the value of the
offset voltage must subtracted from them.

Once voltage measurements are done at VDDA, IO1, and IO2, the measurement is switched back to
current measurement.

By connecting a thermistor between IO1 and VDDA, along with the resistor, the
application can demonstrate temperature measurement. Connectivity for a typical, temperature
mesurement application is shown below. 

                   +-----------+ 
                   |  CEM102   |   <VDDA>
                   |           |     |
                   |           |  <thermistor>
                   |           |     |
                   |        IO1|-----+
                   |           |     |
                   |           |  <resistor>
                   |           |     |
                   |        IO2+-----+
                   +-----------+

The calculation of channel gain is implemented using two simple state machines.
Two variables, `measure_status` and `calib_state`, are used for implementing these
state machines. At the top level, the application begins in calibration state. Once 
calibration is finished, the application changes to regular operation state. During calibration stages, 
these two state machines are moved in tandem while taking different measurements.
After calibration is finished, the `calib_state` state machine is used to move the device 
out of calibration state into regular operation state.

The state machine starts with `measure_status` and `calib_state` being set to
`MEASURE_IDLE` and `CALIB_INITIALIZED`, respectively. Once OTP and Trim values are
read, measure_status is moved to `MEASURE_INITIALIZED`. After this, the application
performs three different current measurements. These are readings of the reference
current, and of the current for each of the channels WE1 and WE2. These measurements are
used to calculate the channel gain for each channel.

For each of the three measurements, the state machine for `measure_status` is
set to `MEASURE_MEASURING` by the application. The SPI callback function moves this
state machine to `MEASURE_READING_RESULTS`, to indicate the availability of the
data from CEM102. The `calib_state` state machine contain three different pairs
of states to track the three different measurements. State transition from
`CALIB_REF_MEASURING` to `CALIB_REF_READING` is used to measure the reference
current. Transition from `CALIB_CH1_MEASURING` to `CALIB_CH1_READING` is used to
measure the current for the channel 1 (WE1). Transition from `CALIB_CH2_MEASURING`
to `CALIB_CH2_READING` is used to measure the current for the channel 2 (WE2).
During the three different measurements, `calib_state` is moved through
`CALIB_REF_READING`, `CALIB_CH1_READING` and `CALIB_CH2_READING` by the SPI
callback function.

After the three measurements have been completed, `calib_state` is set to `CALIB_DONE`.
At this stage, `measure_status` is moved to back to `MEASURE_INITIALIZED` state.

Once the CALIB_DONE state is reached, the demo application can automatically
run diagnostic tests, when enabled. By default, these diagnostics are disabled
through a compiler option `CEM102_DIAG_FUNCTIONS`, which is defined in the
file `Driver_CEM102.h`. There are twelve different types of diagnostic
measurements available. Only six are enabled by default. These default
measurements include:

 1. The accuracy of the calibration current.
 2. The offset current for WE1 and WE2.
 3. The accuracy of the voltage measurement in WE1, WE2, and RE channels.

You can modify the app_cem102.h file to change which diagnostics are performed.
The diagnostics run after the device calibration and before starting the
regular measurements. This process may cause a delay in starting the
measurements. To avoid this delay, you can disable the diagnostics by
either setting `CEM102_DIAG_FUNCTIONS` or `CEM102_DIAG_REQUESTS` to 0.

The diagnostics functionlaity is a new implementation in SDK 1.5. Similar
diagnostic mechanism offered by the existing HAL API `MeasureCurrent` is available
since SDK version 1.4. Therefore, when CEM102_DIAG_FUNCTIONS is set to 1, the 
MeasurementCurrent HAL API would be set to return error code `ERRNO_NOT_IMPLEMENTED`.

After diagnostics is over, the application runs in regular operation state.

The button (SW2) functionality is expanded in SDK 1.5.1. When the button is pressed for more than 5s,
the system will erase the calibration data and the bond list stored in the flash.


There are four CEM102 events that can be reported to the phone: 
`VBAT_THRESHOLD`, `VDDA_ERROR`, `VCC_LOW` and `DIGITAL_RESET`.
The `VBAT_THRESHOLD` warning is sent when there is a possible VDDA dropping the voltage up to 65mV.
The `VDDA_ERROR` error is triggered when there is a severe error with VDDA. How the system handles 
VDDA_ERROR can be set in `app_cem102.h`. 
*   By default, `CEM102_VDDA_ERR_OPERATION` is set to `NO_RETENTION_SLEEP_MODE`. 
        In this mode, when VDDA_ERROR is detected, the system sends a notification to the phone,
        and 10 seconds later, the system enters no-retention sleep. 
*   If `CEM102_VDDA_ERR_OPERATION` is set to `VDDA_ERR_RECOVERY_MODE`, the system maintains
        the current operation mode and attempts to recover from the error. 
The `DIGITAL_RESET` error is set when the CEM102 digital part undergoes a reset. When this is detected,
the system attempts to recover by re-initialize CEM102.
`VCC_LOW` error notification is sent when CEM102 fails to see VCC voltage of 
at least 1.275 volts, while booting.

The RSL15 device's Sleep Mode is supported by the Bluetooth Low Energy
library and the system library. In each loop of the main application, CEM102's operation, 
RTC Scheduler tasks, and the Bluetooth Low Energy activity's tasks are performed 
if necessary. Once the application can switch to Sleep Mode, Bluetooth Low Energy configurations 
and states are saved and the system is put into Sleep Mode; this demonstrates memory retention. 
The system is then woken up by the Bluetooth Low Energy baseband timer or RTC timer, 
or by an interrupt from CEM102. On wakeup, configurations and states are restored. 
The Bluetooth Low Energy connection with the central device, established before going into 
Sleep Mode, is resumed, and normal operations of the application are continued. When wakeup 
is caused by an RTC timeout, the system runs any tasks that are in READY state. After calculating 
the next sleep duration, the application programs the RTC timer and goes back to sleep until 
the next RTC timeout.

The scheduler in the sample code is presented using two tasks, as follows: 
- The first task starts the measurement of RSL15 VBAT with LSAD every two seconds. 
While measuremnent remains unfinished, the system is not allowed to go to sleep.
After 'LSAD_READS_NUM' measurement, the average is calculated. If it is different from 
the previous value, the notification is sent to the central.
- The second task reports the RSL15 VBAT level to the central every 20 seconds.

The tasks have 3 different states: READY, BLOCKED, and SUSPENDED. By default, when a task is created,
it is set to BLOCKED. In this state, the task waits for the RTC timer to expire. When the RTC timer 
is above the threshold, an interrupt is generated, the system wakes up, and the scheduler updates
all BLOCKED tasks' cycle counts in the queue. If the counter has matured, the tasks' state is
set to READY. The scheduler runs the READY tasks and changes them back to BLOCKED. 
If a task is set to SUSPENDED, it is ignored and its cycle count is not updated.
The tasks' states and arrival cycles can be changed with the functions `Scheduler_Set_TaskState()` 
and `Scheduler_Set_ArrivalCycle()`, respectively. 
The scheduler occupies GPIO2 for the cycle calculation. If an external clock source is used for RTC,
GPIO3 will be used as well to feed the clock. 

For more details and a figure, see the CEM102 Software Reference.

The sample application includes a feature that enables LSAD threshold violation. By setting the parameter
cem102_threshold_violation to CEM102_THRESH_VIOL_ENABLED, users can activate this functionality. 
By default, this feature is disabled. Additionally, users can adjust the CH1_TARGET_VIOLATION_CURRENT
value in the app.h file according to their specific requirements. This adjusted value will then be 
converted into the correct threshold value for programming to the LSAD.

The application allows you to configure the Bluetooth Low Energy address type (public or private) and 
the location from which to read the Bluetooth Low Energy address. 
*   By default, the public address type is selected (`GAPM_ADDRESS_TYPE` is configured as 
        `GAPM_CFG_ADDR_PUBLIC` in `app.h`).
*   When the public address type is selected, the application reads the public address from a 
        location defined by `APP_BLE_PUBLIC_ADDR_LOC` in `app.h`. By default, `APP_BLE_PUBLIC_ADDR_LOC` 
        is configured to `BLE_PUBLIC_ADDR_LOC_MNVR`, which is a location in MNVR. However, any other 
        valid locations can be used as needed.
*   The Bluetooth Low Energy address type can be re-configured to private by changing `GAPM_ADDRESS_TYPE`
        from `GAPM_CFG_ADDR_PUBLIC` to `GAPM_CFG_ADDR_PRIVATE` in `app.h`.

The basic sequence of operations and event messages exchanged between the 
application and the Bluetooth stack is presented below: 

  APP <--> Bluetooth Low Energy Stack
  
  Startup

      step 1 --->  GAPM_ResetCmd() - app.c
      step 2 <---  GAPM_CMP_EVT / GAPM_RESET
      --->  GAPM_SetDevConfigCmd() - app_msg_handler.c
      step 3 <---  GAPM_CMP_EVT / GAPM_SET_DEV_CONFIG
      --->  BASS_ProfileTaskAddCmd() - app_msg_handler.c
      step 4 <---  GAPM_PROFILE_ADDED_IND / TASK_ID_BASS
      ----> GATTM_AddAttributeDatabase() / CUST_SVC0 - app_msg_handler.c
      step 5 <---  GATTM_ADD_SVC_RSP / CUST_SVC0 
      --->  GAPM_ActivityCreateAdvCmd() - app_msg_handler.c
      step 6 <---  GAPM_ACTIVITY_CREATED_IND
      --->  GAPM_SetAdvDataCmd() - app_msg_handler.c
      step 7 <---  GAPM_CMP_EVT / GAPM_SET_ADV_DATA 
      --->  GAPM_AdvActivityStart() - app_msg_handler.c

  Connection request / parameters update request / device info request
  
      step 8 <--- GAPC_CONNECTION_REQ_IND
      ---> GAPM_ResolvAddrCmd() - app_msg_handler.c
      ---> GAPC_ConnectionCfm() - app_msg_handler.c
      <--- GAPC_PARAM_UPDATE_REQ_IND
      ---> GAPC_ParamUpdateCfm() - app_msg_handler.c
      <--- GAPC_GET_DEV_INFO_REQ_IND
      ---> GAPC_GetDevInfoCfm() - app_msg_handler.c

  Pairing / Bonding request
  
      <--- GAPC_BOND_REQ_IND / GAPC_PAIRING_REQ
      ----> GAPC_BondCfm() - app_msg_handler.c
      <--- GAPC_BOND_REQ_IND / GAPC_LTK_EXCH
      ----> GAPC_BondCfm() - app_msg_handler.c
      <--- GAPC_BOND_REQ_IND / GAPC_IRK_EXCH
      ----> GAPC_BondCfm() - app_msg_handler.c
      <--- GAPC_BOND_REQ_IND / GAPC_CSRK_EXCH
      ----> GAPC_BondCfm() - app_msg_handler.c
      <--- GAPC_BOND_IND 
      ----> 

  Encrypt request
  
      <--- GAPC_ENCRYPT_REQ_IND
      ---> GAPC_EncryptCfm() - app_msg_handler.c
      <--- GAPC_ENCRYPT_IND 
      ---->

  Disconnection
  
      <--- GAPC_DISCONNECT_IND
      ---> GAPM_StartAdvertiseCmd() - app_msg_handler.c


The application has a NO_RETENTION_SLEEP button, defined as `GPIO_NO_RET_SLEEP_PIN`. 
By default, when the system boots up from Power-On-Reset, it enters RUN mode. 
When the NO_RETENTION_SLEEP button is pressed, it goes to NO_RETENTION_SLEEP, 
halting everything. When the button is pressed again, it wakes up from 
NO_RETENTION_SLEEP mode and the board wakes up in a reset state, starting 
over the initialization described earlier.

Connection Parameters
---------------------
The rules for selecting connection parameters for BLE peripherals that are defined 
in the document Accessory Design Guidelines for Apple Devices, available for download
https://developer.apple.com/accessories/Accessory-Design-Guidelines.pdf
At the time of writing this section, the latest version of the guideline document was R21.

| iOS accessory design guidelines | Value set in Firmware  | Check Status |
| :------------------------------ | :--------------------: | :----------: |
| Slave latency <= 30             |          4             |    Passed    |
| 6 seconds <= connSupervisionTimeout <= 18 seconds (as per R21 document guideline) <br> or  2 seconds <= connSupervisionTimeout <= 6 seconds (as per R11 document guideline)  | 6 seconds | Passed |
| Interval Min modulo 15 ms == 0  |          30 ms           |    Passed    |
| Interval Min >= 15 ms           |          30 ms           |    Passed    |
| Interval Min >= 15 ms           |          30 ms           |    Passed    |
| Interval Min + 15 ms <= Interval Max|  30 ms + 15 ms = 45 ms | Passed |  
| Interval Max * (Slave Latency + 1) <= 2 seconds (R11 document) and 6 seconds (R21 document) | 393.75 ms * (4 + 1) = 1.96875 seconds | Passed |
| Interval Max * (Slave Latency + 1) * 3 < connSupervisionTimeout | 393.75 ms * (4 + 1) * 3 = 5.90625 seconds | Passed |

NOTE: During testing on an Android device (specifically the Google Pixel 7), 
the above parameters were evaluated. If certain devices do not accept these values, 
we recommend adjusting these parameters or utilizing the "Request Connection Priority -> Low Power" 
command in the RSL Central Android app. This command will configure the connection interval 
to 100-125 ms, set the latency to 2, and establish a timeout of 5 seconds.
 
Hardware Requirements
---------------------
This application can be executed on a CEM102 Evaluation and Development Board,
or can be modified to operate on an RSL15 Evaluation and Development Board that 
is paired with a CEM102 device.

Importing a Project
-------------------
To import the sample code into your IDE workspace, refer to the 
*Getting Started Guide* for your IDE for more information.

Verification
------------
To verify that this application is functioning correctly, use a central
device such as the RSL15 Central Android/iOS App 
(https://play.google.com/store/apps/details?id=com.onsemi.central)
(https://apps.apple.com/us/app/rsl15-central/id1562731670?platform=iphone) 
or BLE Explorer (https://www.onsemi.com/rsl15) to scan and establish a 
connection with this peripheral device. 

This application uses the following GPIO pins:
- `DEBUG_SLEEP_GPIO` - To activate the SYSCLK and POWER MODE GPIO, set it to 
                       `DEBUG_SYSCLK_PWR_MODE`. NOTE: In `DEBUG_SYSCLK_PWR_MODE`,
                       jumpers 9-10 and 11-12 (GPIO7-TXD & GPIO8-RXD) on J31 must be removed
                       if you are using EVB 1.4.

- `SYSCLK_GPIO` - Outputs the system clock 
- `POWER_MODE_GPIO` - Indicates Power Mode     

To verify that this application is functioning correctly, trace all signals
as follows:
- Run Mode:
    - `SYSCLK_GPIO`: system clock is 3 or 8 MHz.
    - `POWER_MODE_GPIO`: low     
- Power Mode: 
    - `SYSCLK_GPIO`: off for the whole sleep duration
    - `POWER_MODE_GPIO`: high
    
The system keeps cycling through Run and Power Modes. The timing of this Run-Power
cycles depends on the configured duration of the advertising interval and the 
connection interval.
- The advertising interval is defined by `APP_ADV_INT_MIN` and `APP_ADV_INT_MAX` in `app.h`. 
By default, the advertising interval is set to 40 ms. 
- The connection interval update request is sent from this application to 
the central device; connection interval value is 375 ms, with a slave latency of 6.
It is up to the central device to accept the request. 

To verify the RTC Scheduler, this application uses the following GPIO Pins:
- `DEBUG_SLEEP_GPIO` - To activate the SYSCLK and POWER MODE GPIO, set it to 
                       `DEBUG_RTC_TASKS_MODE`.
- `BASS_RTC_TASK_GPIO` - Outputs the `APP_BASS_Measure_Task` activity

of the RTC Scheduler triggers every 2 seconds. 

To use swmTrace functionality, `DEBUG_SLEEP_GPIO` should be configured to 
`DEBUG_SWMTRACE_MODE`. When this mode is used, the application cannot go to sleep 
while swmTrace is printing. This mode should be only used when debugging is necessary.

Bluetooth Low Energy Abstraction
--------------------------------
This application takes advantage of the Bluetooth Low Energy Abstraction layer on top of 
the Bluetooth Low Energy stack. This provides an extra layer of simplicity and 
modularization to your firmware design, so that you can focus on your specific application.

Debug Catch Mode 
---------------- 
If the device goes into Low Power Mode or resets quickly, it might be difficult to connect 
the device to a debugger. You can hold the `DEBUG_CATCH_GPIO` low to enter Debug Catch Mode, 
which holds the program execution in a `while` loop to make it easier to connect to the debugger. 

To make use of Debug Catch Mode: 

1. Connect the `DEBUG_CATCH_GPIO` to ground (press and hold the SW1 pushbutton on the 
   evaluation board). 
2. Press the RESET button (this restarts the application, then enters Debug Catch Mode, 
   which holds program execution in a `while` loop). 
3. Connect the debugger so that you can re-program or erase the flash. Disconnect `DEBUG_CATCH_GPIO` 
   from ground (releasing SW1 pushbutton on the evaluation board).

***
  Copyright (c) 2023 Semiconductor Components Industries, LLC (d/b/a
  onsemi), All Rights Reserved
