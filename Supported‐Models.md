## Overall information
Saku Overclock support various devices: from desktops to laptops, mini-pcs, embedded systems and aio devices. The key feature of those devices is AMD Ryzen or last A-Series compatible processor. Program will open in **Intel** processor but can't adjust any settings or monitor sensors. Program is designed to work with **AMD** processors. Device manufacturer (vendor) does not matter even if its noname brand, program **will run on any device with a compatible processor**. The manufacturer only affects the availability of certain program features such as power limits, frequency settings, oc mode, etc, but in real cases most likely you will get all functionality without any issues.

## Compatible processors
There you can find your processor name/generation and determine if your system is supported by Saku Overclock

| Cpu line / Generation                                                                                                                                                                                                                                                                                                         | Settings change                           | Sensor monitoring                        |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------------- |
| Intel ----                                                                                                                                                                                                                                                                                                                    | ❌ **Intel processors are not compatible** | ❌**Intel processors are not compatible** |
| AMD E2, A4, A6, A8, A9, A10, A12, FX processors **with** numbers 8--- and 9---, last A-Series line. examples: FX-9800p, A12-9800, A9-9420, etc                                                                                                                                                                                | ✅                                         | ✅                                        |
| AMD Ryzen 3, Ryzen 5, Ryzen 7, Ryzen 9, Ryzen AI, AMD Athlon, AMD Custom CPU, AMD Custom APU, AMD Z1, AMD Z2, basically everything started from 2017 up to current year. examples: AMD Ryzen 3 2200U, AMD Ryzen 5 1600, AMD Athlon 300U, AMD Athlon 3000G, AMD Ryzen 7 7435HS, AMD Ryzen 9 9950X3D, AMD Ryzen Z1 Extreme, etc | ✅                                         | ✅                                        |
Saku Overclock support all Ryzen processors starting from 1000 up to newest Ryzen AI 400 models. If you notice incorrect behavior or problems, please contact me in our  [Discord community](https://discord.com/invite/eFcP6TSjEZ) or in our [Github Issues](https://github.com/Erruar/Saku-Overclock/issues/new).

## Compatible features
> Starting from **4000** ryzen processors line amd implemented **hard restrictions** for some oc features such as **overclocking** and **undervolting**. There you can find table with restrictions on some systems

| Cpu line / Codename                                       | Undervolting    | Overclocking |
| --------------------------------------------------------- | --------------- | ------------ |
| A-Series 8000, 9000, Carrizo, Bristol RIdge, Stoney Ridge | ✅(with igpu uv) | ❌            |

Ryzen CPU lines (numbers after model, like Ryzen 5 1600 -> 1000 line, Ryzen 7 7435HS -> 7000 line). You can google for your CPU model and find your **Codename**, with it you can faster **determine** what features are available for your system. The manufacturer **CAN** affects the availability of certain program features, you might notice some features actually available or unavailable depends on device vendor, its not a bug and its in most cases **unfixable**. If you see characters nearby line - it means those characters are required for this feature, like Ryzen 5 5500U **do not support** undervolting in normal way, but Ryzen 5 5900HX **do**, you can find Mobile 5000, then Mobile 5000HX, if you have Ryzen 5 5500U or any other character after line number name then you should look for usual Mobile 5000, if you have Ryzen 5 5900HX then you should look for Mobile 5000HX in table

| Cpu line / Codename                             | Undervolting     | Overclocking      |
| ----------------------------------------------- | ---------------- | ----------------- |
| Desktop 1000, 2000 Stoney Ridge, Pinnacle Ridge | ✅(w-out igpu uv) | ❌                 |
| Mobile 2000, 3000 Raven Ridge, Dali, Picasso    | ✅                | ❌(deps on system) |
| Desktop 2000, 3000 Raven Ridge, Dali, Picasso   | ✅                | ✅                 |
| Desktop 3000 Matisse                            | ✅(w-out igpu uv) | ✅                 |
| Mobile 4000 Renoir                              | ✅                | ❌(deps on system) |
| Desktop 4000 Renoir                             | ✅                | ✅                 |
| Mobile 5000 Cezanne, Lucienne                   | ❌                | ❌                 |
| Mobile 5000ES (Engeneering Sample) Cezanne      | ✅                | ✅                 |
| Mobile 5000HX Cezanne                           | ✅                | ✅                 |
| Desktop 5000 Cezanne, Vermeer                   | ✅(w-out igpu uv) | ❌                 |
| Desktop 5000G Cezanne                           | ✅                | ❌                 |
| Desktop 5000X Vermeer                           | ✅(w-out igpu uv) | ✅                 |
| Mobile 6000 Rembrandt                           | ❌                | ❌                 |
| Mobile Ryzen 9 6000 Rembrandt (like HS)         | ✅                | ❌                 |
| Mobile 6000ES (Engeneering Sample) Rembrandt    | ✅                | ✅                 |
| Mobile 6000HX Rembrandt                         | ✅                | ✅                 |
| Mobile 7000 Mendocino, Rembrandt, Phoenix       | ❌                | ❌                 |
| Mobile Ryzen 9 7000 Phoenix (like HS)           | ✅                | ❌                 |
| Mobile 7000ES (Engeneering Sample) Phoenix      | ✅                | ✅                 |
| Mobile 7000HX, HX3D Dragon Range                | ✅                | ✅                 |
| Desktop 7000 Raphael                            | ✅                | ❌                 |
| Desktop 7000X Raphael, NON-X3D!                 | ✅                | ✅                 |
| Desktop 7000X3D                                 | ✅                | ❌                 |
| Mobile 8000 Phoenix, Hawk Point                 | ❌                | ❌                 |
| Mobile Ryzen 9 8000 Hawk Point (like HS)        | ✅                | ❌                 |
| Mobile 8000ES (Engeneering Sample) Hawk Point   | ✅                | ✅                 |
| Mobile 8000HX Phoenix, Hawk Point               | ✅                | ✅                 |
| Desktop 8000 Phoenix                            | ✅                | ✅                 |
| Desktop 9000 Granite Ridge                      | ✅                | ❌                 |
| Desktop 9000G Gorgon Point                      | ✅                | ✅                 |
| Desktop 9000X, 9000X3D Granite Ridge            | ✅                | ✅                 |
| Mobile 100 Rembrandt                            | ❌                | ❌                 |
| Mobile 200 Hawk Point                           | ❌                | ❌                 |
| Mobile Ryzen 9 200 Hawk Point                   | ✅                | ❌                 |
| Mobile AI 300 Krackan Point                     | ❌                | ❌                 |
| Mobile AI 9 300 Strix Point                     | ✅                | ❌                 |
| Mobile AI 9 HX 300 Strix Point                  | ✅                | ✅                 |
| Mobile AI Max 300 Strix Halo                    | ✅                | ✅                 |
| Mobile 400 Gorgon Point                         | ❌                | ❌                 |
| Mobile AI 400 Gorgon Point                      | ❌                | ❌                 |
| Mobile AI 9 400 Gorgon Point                    | ✅                | ❌                 |
| Mobile AI 9 HX 400 Gorgon Point                 | ✅                | ✅                 |
| Mobile AI Max 400 Gorgon Halo                   | ✅                | ✅                 |
| Mobile 500 Medusa Point                         | ❌                | ❌                 |
| Mobile AI 500 Medusa Point                      | ❌                | ❌                 |
| Mobile AI 9 HX 500 Medusa Point                 | ✅                | ❌                 |
| Mobile AI 9 HX 500 Medusa Point                 | ✅                | ✅                 |
| Mobile AI Max 500 Medusa Halo                   | ✅                | ✅                 |

On most systems undervolting feature is unavailable not by Saku Overclock reasons, but by **AMD restrictions**. We'll have a workaround for it in future. Please double check your CPU with this table to determine available features. 

## About Overclocking
Overclocking can be available on HX or X Ryzen systems. On systems without 'X' character in naming you can adjust frequency only in chip specific range, below **chip maximum frequency**