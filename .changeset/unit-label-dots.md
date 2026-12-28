---
"raqam": patch
---

Unit labels that contain a dot (`pl-PL` "km/godz.", `ru-RU` "дн.", `th-TH` "กม./ชม.") no longer break parsing. The label's dot was read as a decimal point, so decimal values parsed as `null` and `NumberField` cleared the input on blur.
