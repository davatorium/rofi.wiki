# Code indentation

Before committing indent the code using the indent **make** target:

```bash
make indent
```
We currently use [uncrustify](http://uncrustify.sourceforge.net/) for indenting. Regrettable it is not always stable and makes changes between versions, run indent and discard all the files not originally modified.

# Speed

**Rofi** focuses on speed, use the [timing output](Debugging Rofi#timing-traces) to verify that the startup speed has not suffered.


