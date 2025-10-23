Как вообще работает графическая оболочка и anydesk? Графическая оболочка не может отображаться для root пользователей, поэтому иногда возникают проблемы при доступе к удалённому рабочему столу через Anydesk. Для устранения этой проблемы необходимо завести виртуальный монитор, чтобы была возможность подключения пользователей через Anydesk.

1. Для начала удостоверимся, что установлено/установим xfce и lightdm(не графическая оболочка, а менеджер, который ими управляет)
	`sudo apt update`
	`sudo apt install -y xfce4 xfce4-goodies lightdm`

Если в процессе спросят, какой дисплей-менеджер выбрать — выбери **lightdm**.

2. Устанавливаем dummy-драйвер, он нужен для работы виртуального монитора.
	`sudo apt install -y xserver-xorg-video-dummy`

3. Проверим, что в конфиге /etc/X11/xorg.conf есть всё нужное:
Section "Device"
    Identifier  "DummyDevice"
    Driver      "dummy"
    VideoRam    256000
EndSection

Section "Monitor"
    Identifier  "DummyMonitor"
    HorizSync   28.0-80.0
    VertRefresh 48.0-75.0
    Modeline "1920x1080"  172.80 1920 2040 2248 2576  1080 1081 1084 1118
    Option "PreferredMode" "1920x1080"
EndSection

Section "Screen"
    Identifier  "DummyScreen"
    Device      "DummyDevice"
    Monitor     "DummyMonitor"
    DefaultDepth 24
    SubSection "Display"
        Depth 24
        Modes "1920x1080"
    EndSubSection
EndSection

Section "ServerLayout"
    Identifier  "DummyLayout"
    Screen      "DummyScreen"
EndSection

Если конфига нет, то создаём и заполняем.

4. Перезапустим lightdm:
	`sudo systemctl restart lightdm`

5. Проверим, что Xorg есть и работает:
	`ps -e | grep Xorg`

Должно вывестись:  3079 ? 00:00:00 Xorg. Значит, Х-сервер запущен.

6. Проверим, работает ли xfce:
	`ps -e | grep xfce`

Должно вывестись: `xfce4-session`, `xfce4-panel`, `xfce4-notifyd`


**Если не видим ничего, то погнали чинить.** 
	6.1 Проверим, какие у нас есть графические оболочки на сервере:
		`ls /usr/share/xsessions/`

Может быть что-то такое: 
	`xfce.desktop`
	`gnome.desktop`
	`ubuntu.desktop`


6.2 Проверим, какой сеанс выбран по умолчанию:
	`cat /var/lib/AccountsService/users/* | grep -i xfce`

Если ничего не нашлось — LightDM не знает, что запускать. В таком случае зададим XFCE как дефолтную сессию вручную:
	`sudo update-alternatives --config x-session-manager`

На экран выведется список:
There are 3 choices for the alternative x-session-manager (providing /usr/bin/x-session-manager).

  Selection    Path                    Priority   Status
------------------------------------------------------------
  0            /usr/bin/startxfce4      50        auto mode
  1            /usr/bin/gnome-session   50        manual mode
* 2            /usr/bin/startxfce4      50        manual mode
  3            /usr/bin/xfce4-session   40        manual mode

Press <enter> to keep the current choice[*], or type selection number:

Здесь выбираем /usr/bin/startxfce4, номер 2

6.3 Перезапускаем lightdm:
	`sudo systemctl restart lightdm`

Проверяем:
	ps -e | grep xfce

Если появится 
`xfce4-session`, `xfce4-panel`, `xfce4-notifyd`, то всё окей


7. Если Anydesk всё ещё не робит, то добавим пользователя по умолчанию для lightdm, т.к. он не может root пользователю назначить графическую оболочку.

	sudo nano /etc/lightdm/lightdm.conf

Вставь (если файла нет — создай):
[Seat:*]
autologin-user=remoteuser
autologin-user-timeout=0
user-session=xfce
greeter-session=lightdm-gtk-greeter

Перезапускаем lightdm:
sudo systemctl restart lightdm