# CPU Family Support Functions Table

* ✅ Supported 
* ⚠ Supported, but strange effect
* ⛔ Fully not supported or command haven't found

## Overclocking page
### Ryzen Mobile

Supported Parameters:

| Common<br>features                                                            | Raven<br>Dali<br>Picasso<br>FireFlight | Renoir<br>Lucienne<br>Cezanne | VanGogh | Mendocino<br>Rembrandt<br>Phoenix<br>Phoenix 2<br>StrixPoint<br>DragonRange |
| ----------------------------------------------------------------------------- | -------------------------------------- | ----------------------------- | ------- | --------------------------------------------------------------------------- |
| CPU Overclocking<br>Section                                                   | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| Max CPU temp                                                                  | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| Max cHTC temp                                                                 | ⚠                                      | ⚠                             | ⚠       | ⚠                                                                           |
| Sustained Power<br>Limit (STAPM)                                              | ✅                                      | ✅                             | ✅       | ⚠                                                                           |
| Actual Power<br>Limit (Real, FAST)                                            | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| Average Power <br>Limit (AVG, SLOW)                                           | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| Time of slow<br>freq rise                                                     | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| Time of fast<br>freq rise                                                     | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| VRM Tuning<br>Section                                                         | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| VRM Max EDC                                                                   | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| VRM Max TDC                                                                   | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| SoC Max EDC                                                                   | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| SoC Max TDC                                                                   | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| PSI0 VDD <br>Max EDC                                                          | ⚠                                      | ⚠                             | ✅       | ✅                                                                           |
| PSI0 SoC <br>Max EDC                                                          | ⚠                                      | ⚠                             | ✅       | ✅                                                                           |
| Restore freq<br>time<br>(Prochot deassert)                                    | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| iGPU and CPU<br>Subsystem clocks<br>Section                                   | ✅                                      | ⛔                             | ⛔       | ⛔                                                                           |
| Min-max<br>SoC clock                                                          | ✅                                      | ⛔                             | ⛔       | ⛔                                                                           |
| Min-max<br>Inf fabric clock                                                   | ✅                                      | ⛔                             | ⛔       | ⛔                                                                           |
| Min-max<br>VCE clock<br>(VCN)                                                 | ⚠                                      | ⛔                             | ⛔       | ⛔                                                                           |
| Min-max<br>Data Latch clock                                                   | ✅                                      | ⛔                             | ⛔       | ⛔                                                                           |
| Min-max<br>iGPU Clock                                                         | ⚠                                      | ⛔                             | ⛔       | ⛔                                                                           |
| Min-max<br>CPU Freq                                                           | ⚠                                      | ⛔                             | ⛔       | ⛔                                                                           |
| Fix dGPU freq<br>State                                                        | ⚠                                      | ⛔                             | ⛔       | ⛔                                                                           |
| Fix 0,4 GHz freq                                                              | ✅                                      | ⛔                             | ⛔       | ⛔                                                                           |
| Advanced CPU<br>Parameters<br>Section                                         | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| Advanced OC<br>(OC MODE)                                                      | ⚠                                      | ✅                             | ✅       | ✅                                                                           |
| iGPU Max TDC                                                                  | ⛔                                      | ⛔                             | ✅       | ⛔                                                                           |
| PBO Scalar                                                                    | ⚠                                      | ✅                             | ⛔       | ✅                                                                           |
| VRM CVIP TDC                                                                  | ⛔                                      | ⛔                             | ✅       | ⛔                                                                           |
| iGPU Max EDC                                                                  | ⛔                                      | ⛔                             | ✅       | ⛔                                                                           |
| PSI3 CPU Max <br>EDC                                                          | ⛔                                      | ⛔                             | ✅       | ⛔                                                                           |
| PSI3 GFX Max <br>EDC                                                          | ⛔                                      | ⛔                             | ✅       | ⛔                                                                           |
| iGPU Max Temp                                                                 | ⛔                                      | ⚠                             | ⛔       | ✅                                                                           |
| dGPU Max Temp                                                                 | ⛔                                      | ⚠                             | ⛔       | ✅                                                                           |
| iGPU Actual <br>Power Limit                                                   | ⛔                                      | ⚠                             | ⛔       | ✅                                                                           |
| Laptop Power<br>Limit                                                         | ⛔                                      | ⚠                             | ⛔       | ⛔                                                                           |
| Fixed iGPU<br>Freq                                                            | ⛔                                      | ✅                             | ✅       | ✅                                                                           |
| Fixed CPU<br>Freq                                                             | ⚠                                      | ✅                             | ⛔       | ✅                                                                           |
| Fixed CPU<br>Voltage                                                          | ⚠                                      | ✅                             | ⛔       | ⛔                                                                           |
| Preferred Mode                                                                | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| CPU Power States<br>Section                                                   | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| All parameters <br>From CPU <br>Power States<br>Section                       | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| PState Voltage<br>Changing                                                    | ✅                                      | ✅                             | ⛔       | ⛔                                                                           |
| All Cores Curve<br>Optimizer Setting<br>s Section                             | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| All parameters <br>From All Cores <br>Curve<br>Optimizer Setting<br>s Section | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| Per Core Curve <br>Optimizer Setting<br>s Section                             | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| All parameters <br>From Per Core <br>Curve Optimizer <br>Settings Section     | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| SMU Parameters<br>Editor Section                                              | ✅                                      | ✅                             | ✅       | ✅                                                                           |
| SMU Functions<br>Manager                                                      | ✅                                      | ✅                             | ✅       | ✅                                                                           |

## Details for ⚠
### Max cHTC Temperature
- command is accepred
- on most devices error while applying and no results
- can be changed directly in A01D_DXE BIOS settings if command isn't working

## Custom STAPM value range for Zen3
With Zen3 AMD did add a new way to prevent adjustments beyond a definable point. Vendors can now apply upper limits to all PM Table values.

For Example: if the Manufacture decide to limit your device to VRM Current of 60A or SLOW Limit of 35W the following things will happen:
- All adjustments return success, even if value did not get set
- only values below the limit get applied
- values above the value range like 70A and 40W get changed to 60.001 mA and 35.001 mW

Luicenne don't have this new feature because it is Zen2. For example, HP does ship Luicenne and Cezanne in the same product line but only the Cezanne APUs do have this new value range cap.

We are not sure which parameters can capped by the new limit. So far, we did see this feature in action for these parameters:
- Actual Power Limit (Real, FAST) (30W HP Probook 455 G8 with 5600U)
- Average Power Limit (AVG, SLOW) (25W HP Probook 455 G8 with 5600U)
- VRM Max TDC (60A Lenovo Legion 7 with 5900HX)

We have found at least one workaround. A clever combination of Limit and Time change commands in the correct order with the correct delay can reset the STAPM time. Resetting the timer allows to never reach the STAPM limit. It does only help if you have a Zen3 device with disabled SSTv2 (STAPM will be used in this case) and if your vendor did limit the range of allowed value to an insufficient maximum.
1. Reduce STAPM limit by 5W
1. set STAPM duration to 0
1. wait 10ms until the 0 did clear the calculated power usage history
1. set STAPM duration back to max time
1. set STAPM limit back to max

The whole process takes around 15-25ms. If you set the STAPM duration to max possible value (usually 500) you improve the trick because you need to reset the usage less often. 

There is an untested adjustment which may makes this workaround unnecessary. But you cannot automate it, and it takes some time to set it up. It is the way of changing the limits, but we don't know if this does help.
- https://github.com/sibradzic/stapmlifier 
- or if you want to do it on Windows: https://www.reddit.com/r/Amd/comments/gzd96u/for_anyone_having_problems_getting_ryzen/

If you want to try it out, let us know if this does help to extend this documentation.

### PSI0 values
- commands are accepted
- value does change, default limit is 0 and the psi0 usage does always report 0

### Picasso Min-max VCE (VCN) Clock
- Picasso CPUs line doesn't support custom frequency for Video Core Next Unit

Small Annotation
>Have you ever heard of Quick Sync Video or NVENC? Maybe CUDA sounds familiar. All of the three are hardware acceleration technologies developed by Intel and Nvidia, respectively. AMD also has its own unique hardware accelerated video encoding/decoding technique. That was VCE, now evolved into VCN. In this text, you will know what VCE/VCN is, and what AMD GPUs/APUs support VCE. Generally speaking, VCE is a kind of hardware accelerated video encoding mode in AMD. Surely there is hardware accelerated video decoder as well - UVD (Unified Video Decoder). AMD integrates a Multimedia Accelerator in its GPUs and APUs, inside which ASIC[1] - VCE implements H.264 / MPEG-4 AVC video encoding only. VCE is the abbreviateion of Video Coding Engine. There are some other full names: Video Coding Engine, Video Compression Engine or Video Codec Engine. VCE is also known as AMF - Advanced Media Framework.

### Raven Min-max iGPU Clock
- command is accepted
- no value change can be found or measured on 2500U
- on some devices it will work if you avoid using frequencies multiple of 10. Play around with values like 917, and it may work.
- on some devices **UNKNOWN_CMD** and no way to interact with it

### STTv2 Dependencies Renoir / Lucienne / Cezanne

#### What is that STTv2?

![STTv2](https://github.com/user-attachments/assets/1a249d8c-8e2a-43ef-a438-e3ba4504b9e1)

> Image source: https://www.anandtech.com/show/15624/amd-details-renoir-the-ryzen-mobile-4000-series-7nm-apu-uncovered/4

STTv2 is a new algorithm for **AMD SmartShift** and System Temperature Tracking, which locking the STAPM and use whole all Laptop TDP level (CPU + dGPU) as Power Limit for power efficiency.

#### Sustained Power Limit (STAPM)
Only usable if STTv2 is disabled, if STTv2 is enabled:
- command is accepted
- value does change, but gets directly overwritten by STTv2 (Actual Power Limit (Real, FAST) or Laptop Power Limit parameters)

#### stapm-time
Only usable if STTv2 is disabled, if STTv2 is enabled:
- command is accepted
- no value change

#### dgpu-skin-temp apu-skin-temp skin-temp-limit
Only usable if STTv2 is enabled, If STTv2 is disabled:
- command is accepted
- limit does change, but has no effect because usage value is not reported

### Renoir apu-slow-limit
- command is accepted
- value does change, but we cannot see any difference on PRO 4750U

  *if there is no limit from 'apu-skin-temp' and stapm/fast/slow/skin power setting, it will take effect.

  tested on Lenovo XiaoXin Pro 13ARE 2020 4800U (BIOS:F0CN30WW)



# Processors of contributors
The following processors was used to create the support matrix
## [Raven Ridge](https://en.wikichip.org/wiki/amd/cores/raven_ridge) (Zen)
- R3 2200U
- R3 2300U
- R5 2500U
- R7 2700U
- Ryzen Embedded V1000
- 2400G
## [Picasso](https://en.wikichip.org/wiki/amd/cores/picasso) (Zen+)
## [Dali](https://en.wikichip.org/wiki/amd/cores/dali) (Zen)
## [Renoir](https://en.wikichip.org/wiki/amd/cores/renoir) (Zen 2)
- PRO 4750U
- R7 4800U
## [Lucienne](https://en.wikichip.org/wiki/amd/cores/lucienne) (Zen 2)
- 5500U
## Van Gogh (Zen 2)
- Aerith (Steam Deck)
## [Cezanne](https://en.wikichip.org/wiki/amd/cores/cezanne) (Zen 3)
- 5800HS
- 5600U
## Rembrandt (Zen 3+)
- 6800U
## Phoenix
 - Z1 and Z1 Extreme

# Laptop/Motherboards
- HP db-series
- ThinkPad A485
- ThinkPad E485/E585
- ThinkPad T14s
- Lenovo Yoga14s ARE 2020 (Chinese Edition)
- Lenovo XiaoXin Pro 13ARE 2020 4800U (BIOS:F0CN30WW)
- Lenovo Legion Go
- ASUS ROG Flow X13
- ASUS Vivobook X505ZA
- ASUS ROG Ally
- Steam Deck
