Для подключения библиотеки нужно добавить в файл проекта (.pro) следующие строки:
```
LIBS += -L$$PWD/../PartsEngine -lPartsEngine
INCLUDEPATH += ../PartsEngine/
DEPENDPATH += $$PWD/../partsEngine
PRE_TARGETDEPS += $$PWD/../partsEngine/libPartsEngine.a
```