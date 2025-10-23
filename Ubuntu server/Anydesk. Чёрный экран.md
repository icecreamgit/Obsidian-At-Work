Бывает, что графический движок у Anydesk перестаёт работать и просто выдаёт "чёрный экран" при попытке к нему подключиться. Если мы предположим, что у нас уже стоит `ubuntu-desktop-minimal` с драйвером `xserver-xorg-video-dummy`, то нужно проверить следующие несколько моментов:


1. Проверим, а есть ли у нас вообще этот драйвер:
				`ls /usr/lib/xorg/modules/drivers/ | grep dummy`

Ответ должен быть следующим: 
						dummy_drv.so



2. Для работы драйвера нужно проверить есть ли файл с конфигом:
						/etc/X11/xorg.conf

Если его нет, то создаём и добавляем следующую запись (используем nano `путь к файлу`):
 Section "Device"
    Identifier  "DummyDevice"
    Driver      "dummy"
    VideoRam    256000
EndSection

Section "Monitor"
    Identifier  "DummyMonitor"
    HorizSync   28.0-80.0
    VertRefresh 48.0-75.0
EndSection

Section "Screen"
    Identifier  "DummyScreen"
    Device      "DummyDevice"
    Monitor     "DummyMonitor"
    DefaultDepth 24
    SubSection "Display"
        Depth   24
        Modes   "1920x1080"
    EndSubSection
EndSection

Section "ServerLayout"
    Identifier  "DummyLayout"
    Screen      "DummyScreen"
EndSection

Если там что-то есть, то удаляем и вставляем то, что указано выше.


3. Проверяем, запущены ли сессии:
						ps aux | grep X

Если не видно активного Xorg процесса, значит графическая сессия не запущена.

Можно запустить вручную:
					sudo systemctl start gdm


4. Проверяем переменные окружения, должно вывестись :0
						echo $DISPLAY

5. Перезагружаем систему, если всё ок:
					sudo systemctl restart gdm


