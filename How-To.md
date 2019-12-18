### How to subroutinize a CFF2 font:
```
cp myfont.otf mynewfont.otf
tx -cff2 +S +b myfont.otf > mytable.CFF2
sfntedit -a CFF2=mytable.CFF2 mynewfont.otf
```
