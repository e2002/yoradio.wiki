### Configuration structures of widgets
---
```cpp
/*  Widget  */
/*  exsample:  */
/*  const WidgetConfig iptxtConf PROGMEM = { 4, 60, 1, WA_LEFT };  */
struct WidgetConfig {
  uint16_t left; 
  uint16_t top; 
  uint16_t textsize;
  WidgetAlign align;
};

/*  Scroll Widget  */
/*  exsample:  */
/*  const ScrollConfig title1Conf PROGMEM = {{ 4, 50, 2, WA_LEFT }, 140, true, 160-8, 5000, 4, 30 };  */
struct ScrollConfig {
  WidgetConfig widget;
  uint16_t buffsize;      // char buffer size
  bool uppercase;
  uint16_t width;         // width in pixels
  uint16_t startscrolldelay;
  uint8_t scrolldelta;
  uint16_t scrolltime;
};

/*  Fill Widget  */
/*  exsample:  */
/*  const FillConfig metaBGConf PROGMEM = {{ 0, 0, 0, WA_LEFT }, 320, 38, false };  */
struct FillConfig {
  WidgetConfig widget;
  uint16_t width;
  uint16_t height;
  bool outlined;
};

/*  Progress Widget  */
/*  exsample:  */
/*  const ProgressConfig bootPrgConf PROGMEM = { 90, 14, 4 };  */
struct ProgressConfig {
  uint16_t speed;
  uint16_t width;     // in chars
  uint16_t barwidth;
};

/*  VU Bands Config  */
/*  exsample:  */
/*  const VUBandsConfig bandsConf PROGMEM = { 24, 100, 4, 2, 10, 5 };  */
struct VUBandsConfig {
  uint16_t width;
  uint16_t height;
  uint8_t  space;
  uint8_t  vspace;
  uint8_t  perheight;
  uint8_t  fadespeed;
};

/*  Move Config  */
/*  exsample:  */
/*  move weathet string to new position when player is playing  */
/*  const MoveConfig weatherMove PROGMEM = { 8, 97, 320-16 };  */
struct MoveConfig {
  uint16_t x;
  uint16_t y;
  int16_t width;
};
```