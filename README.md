# tg-alarm-macro

Звонит человеку в Telegram Desktop пока он не напишет. Работает через скриншоты и клики.

Только Windows. Нужен Telegram Desktop.

```
pip install -r requirements.txt
python tg_alarm_macro.py --calibrate
```

Навести мышь на кнопку звонка → Enter, потом на кнопку отбоя → Enter.

Настройки в начале файла: имя чата, интервал, длительность звонка.

```
python tg_alarm_macro.py
```

Скриншотит чат, звонит, ждёт, сравнивает скриншоты. Если появилось новое сообщение — орёт.
