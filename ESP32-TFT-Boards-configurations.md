Remove resistors R17 and RP20 from the board: \
![R17R20-240](https://user-images.githubusercontent.com/4333855/198954406-c6997059-4f97-4d22-bf89-a3e045147742.jpg)

### ESP32-2432S028R
![ESP32-2432S028R](https://user-images.githubusercontent.com/4333855/198953531-63e1fd0f-d13b-4827-9e03-405a2a6048d8.jpg)

https://aliexpress.com/item/1005004502250619.html
```cpp
#define DSP_MODEL           DSP_ILI9341
#define DSP_HSPI            true
#define LED_INVERT          true
#define TFT_CS              15
#define TFT_DC              2
#define TFT_RST             -1
#define LED_BUILTIN         17
#define BRIGHTNESS_PIN      21
#define I2S_DOUT            22
#define I2S_BCLK            16
#define I2S_LRC             4
#define TS_MODEL            TS_MODEL_XPT2046
#define TS_SPIPINS          25, 39, 32    /* SCK, MISO, MOSI */
#define TS_CS               33
#define IR_PIN              27
#define LIGHT_SENSOR        34
#define AUTOBACKLIGHT_MAX   1024
```
---
### ESP32-3248S035C
![ESP32-3248S035C](https://user-images.githubusercontent.com/4333855/198953926-1a5d7707-e0eb-4d86-82cf-8c859b44b87a.jpg)


https://aliexpress.com/item/1005004632953455.html?sku_id=12000029911293172
```cpp
#define DSP_MODEL           DSP_ST7796
#define DSP_HSPI            true
#define LED_INVERT          true
#define TFT_CS              15
#define TFT_DC              2
#define TFT_RST             -1
#define LED_BUILTIN         17
#define BRIGHTNESS_PIN      27
#define SDC_CS              5
#define I2S_DOUT            22
#define I2S_BCLK            16
#define I2S_LRC             4
#define TS_MODEL            TS_MODEL_GT911
#define IR_PIN              21
#define LIGHT_SENSOR        34
#define AUTOBACKLIGHT_MAX   1024
```