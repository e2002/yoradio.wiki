| Model  | Description | Link   |
| ------ | ------      | ------ |
| **DSP_DUMMY**        | without display (by default) | -                                                 |
| **DSP_ST7735** *      | see note [[1]](#1-dsp_st7735)                   | https://aliexpress.com/item/1005002822797745.html |
| **DSP_SSD1306**      | 128x64 0.96'                 | https://aliexpress.com/item/1005001621806398.html |
| **DSP_NOKIA5110**    | 84x48 1.6'                   | https://aliexpress.com/item/1005001621837569.html |
| **DSP_ST7789**       | 320x240  2.4'                | https://aliexpress.com/item/32960241206.html      |
| **DSP_SH1106**       | 128x64   1.3'                | https://aliexpress.com/item/32683094040.html      |
| **DSP_1602I2C**      | 16x2                         | https://aliexpress.com/item/32305776560.html      |
| **DSP_SSD1306x32**   | 128x32   0.91'               | https://aliexpress.com/item/32798439084.html      |
| **DSP_SSD1327**      | 128x128  1.5'                | https://aliexpress.com/item/1005001414175498.html |
| **DSP_ILI9341**      | 320x240  3.2'                | https://aliexpress.com/item/33048191074.html      |
| **DSP_SSD1305**      | 128x64   2.4' SSD1305 and SSD1309 SPI | https://aliexpress.com/item/32950307344.html |
| **DSP_SH1107**       | 128x64   1.3'                | https://aliexpress.com/item/4000551696674.html    |
| **DSP_1602**         | 16x2                         | https://aliexpress.com/item/32685016568.html      |
| **DSP_GC9106**       | 160x80 0.96' (looks like ST7735S, but it's not him) | https://aliexpress.com/item/32947890530.html |
| **DSP_2004I2C**      | 20x4                         | https://aliexpress.com/item/32783128355.html      |
| **DSP_2004**         | 20x4                         | https://aliexpress.com/item/32783128355.html      |
| **DSP_SSD1305I2C**   | 128x64 2.4' SSD1305 and SSD1309 I2C  | https://aliexpress.com/item/32950307344.html |
| **DSP_ILI9225**      | 220x176  2.0'               | https://aliexpress.com/item/32952021835.html      |
| **DSP_ST7789_240**   | 240x240  1.3' see note [[2]](#2-dsp_st7789_240)    | https://aliexpress.com/item/32996979276.html      |
| **DSP_ST7796**       | 480x320  3.5'                | https://aliexpress.com/item/1005004632953455.html?sku_id=12000029911293172      |
| **DSP_GC9A01A**      | 240x240  1.28'               | https://aliexpress.com/item/1005004069703494.html?sku_id=12000029869654615      |
| **DSP_ILI9488**      | 480x320  3.5'                | https://aliexpress.com/item/1005001999296476.html?sku_id=12000018365356570      |
| **DSP_ILI9486**      | 480x320  3.5'                | https://aliexpress.com/item/1005001999296476.html?sku_id=12000018365356568      |                    
| **DSP_SSD1322**      | 256x64  2.8' see note [[3]](#3-dsp_ssd1322)    | https://aliexpress.com/item/1005003480981568.html      |
| **DSP_ST7920**       | 128x64  2.6' see note [[4]](#4-dsp_st7920)   | https://aliexpress.com/item/32699482638.html      |
| **DSP_ST7789_76**    | 284x76  2.25' see note [[5]](#5-dsp_st7789_76)                | https://aliexpress.ru/item/1005009016973081.html      |
| **DSP_2002I2C**      | 20x2                         | https://aliexpress.com/item/32812259852.html      |
| **DSP_2002**         | 20x2                         | https://aliexpress.com/item/32812259852.html      |
| **DSP_ST7789_170**   | 320x1706  1.9'               | https://aliexpress.com/item/1005008723378017.html |
---
                  
#### [1] DSP_ST7735 
This display model is used with an additional **DTYPE** parameter. <br /> exsample: `#define DTYPE INITR_BLACKTAB`
| DTYPE  | Description | Link   |
| ------ | ------      | ------ |
| **INITR_BLACKTAB**    | 160x128  1.8' (by default) | https://aliexpress.ru/item/1005002822797745.html | 
| **INITR_144GREENTAB** | 1.44' 128x128              | https://aliexpress.ru/item/1005002822797745.html |
| **INITR_MINI160x80**  | 0.96' 160x80 ST7735S       | -                                                |
| **INITR_GREENTAB**    | -                          | -                                                |
| **INITR_REDTAB**      | -                          | -                                                |
---

#### [2] DSP_ST7789_240 
ST7789 requires further development when used in conjunction with the VS1053 module <br />
See the link https://www.instructables.com/Adding-CS-Pin-to-13-LCD/

---
#### [3] DSP_SSD1322
The display is connected in 4SPI mode. To activate this mode, you need to set the jumpers in a certain way 
![SSD1322](https://user-images.githubusercontent.com/4333855/226093622-ad787def-c936-4e90-b990-3adc2f2d359d.jpg)

Connection:
|DSP |     |    ESP|
| ------ | ------      | ------ |
|1       |»    |GND|
|2       |»    |5V|
|4       |»    |18 (SCK)|
|5       |»    |23 (MOSI)|
|14      |»    |TFT_DC|
|15      |»    |TFT_RST|
|16      |»    |TFT_CS|

---
#### [4] DSP_ST7920
![ST7920](https://user-images.githubusercontent.com/4333855/226093894-dc0181be-7510-4c4a-88d1-15e74fa08a86.jpg)

Connection:
|DSP     |     |ESP|
| ------ | ------      | ------ |
|1       |»    |GND|
|2       |»    |5V|
|4       |»    |TFT_CS|
|5       |»    |23 (MOSI)|
|6       |»    |18 (SCK)|
|15      |»    |GND|
|17      |»    |EN|
|19      |»    |BRIGHTNESS_PIN|
|20      |»    |GND|
---
#### [5] DSP_ST7789_76
The brightness pin of this display should be pulled up to GND\
\
<img width="600" height="263" alt="DSP_ST7789_76" src="https://github.com/user-attachments/assets/e50babb6-b606-4679-af66-881d483cbab6" />
