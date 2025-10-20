# Как забрать из докера образ через консоль (линух, винда):

Достаточно команды `docker save имя образа`

# Пушим .tar файл образа
Для начала необходимо зарегистрироваться/получить доступ к dockerhub:
	`docker login` - проверить, нет ли действующих подключений к докеру. Если нет вывода `Loggin succeeded`, то смотрим что делать дальше

	docker login -u <username> 
	например, docker login -u support@rxgroup.ru
	далее запросят пароль, вводим его.

Видим на экране Loggin succeeded, идём далее

Теперь проверяем наличие образов в docker:
	`docker image`
	
`REPOSITORY                 TAG       IMAGE ID       CREATED        SIZE`
`dan/test-image             latest    315c58769d32   3 weeks ago    21.2GB`
`mongo                      latest    bf41aa48a1cc   7 weeks ago    1.22GB`

Теперь запускаем извлечение образа из tar - файла:
	docker load -i .\aboba.tar

Теперь этот файл появляется в образах нашего docker и его можно запушить:
	`docker push rxprom/glowing-egg:latest`
	
Тег указываем обязательно (latest) rxprom - имя dockerhub - пользователя, glowing-egg - название образа в докере.