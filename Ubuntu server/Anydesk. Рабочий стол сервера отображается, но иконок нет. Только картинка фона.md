Это исправляется просто. Посмотрим статус lightdm через 
	systemctl status lightdm

lightdm.service - 
Light Display Manager 
Loaded: loaded (/lib/systemd/system/lightdm.service; **indirect**; vendor preset: **enabled**) 
Active: active (**running**) since Tue 2025-10-21 16:33:06 +07; 7s ago Docs: man:lightdm(1)

Видим, что один статус inderect, это не плохо, Это просто означает, что: Служба **не включена напрямую** через `systemctl enable lightdm`, а **включена косвенно** через системную цель (обычно `display-manager.service`).

Но для нас это проблема) Поэтому включаем lightdm следующей командой:
	systemctl enable lightdm

Получаем логи:
lightdm.service - 
Light Display Manager 
Loaded: loaded (/lib/systemd/system/lightdm.service; **enabled**; vendor preset: **enabled**) 
Active: active (**running**) since Tue 2025-10-21 16:33:06 +07; 7s ago Docs: man:lightdm(1)