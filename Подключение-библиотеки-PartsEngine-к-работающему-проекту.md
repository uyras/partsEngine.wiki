Для подключения библиотеки нужно добавить в файл проекта (.pro) следующие строки:
```
LIBS += -L$$PWD/../PartsEngine -lPartsEngine
INCLUDEPATH += ../PartsEngine/
```