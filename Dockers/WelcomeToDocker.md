## Welcome to Docker

> **Это задание лучше выполнять в WSL или в другом полноценном Linux!**

- > Никогда в разработке не используйте русские имена файлов и каталогов!
- > Никогда в разработке не используйте пробелы и спец.символы в именах файлов и каталогов!
- > Перед созданием проекта убедитесь, что порт 8084 не занят другим приложением!
- > Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!

Это репозиторий для новых пользователей, начинающих работу с **Docker**

Для выполнения задания создайте в репозитории отдельную папку `Docker`, в ней папку `img` и папку `WelcomeToDocker` и в ней файл `README.md`.

Выполните все этапы работы с проектом по примеру с [Nginx](/content/Docker/ImageLibrary/Nginx.md)

> Перед созданием проекта убедитесь, что порт `8088` не занят другим приложением!

Проверить порт `8088` для **Linux/Mac/WSL**:
```shell
# Проверьте, занят ли порт
netstat -tuln | grep :8088
```
> Если эта команда ничего не возвращает, то порт свободен

Проверить порт `8088` для **Windows**:
```shell
netstat -aon | findstr :8088
```

![alt text](./img/WTD%201.png)

Загрузить образ и запустить контейнера
```shell
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```

[Открыть http://localhost:8088 в браузере](http://localhost:8088)


Зайти в контейнер
```shell
docker exec -it welcome-to-docker /bin/sh
```

![alt text](./img/WTD%202.png)

или
```shell
MSYS_NO_PATHCONV=1 docker exec -it welcome-to-docker /bin/sh
```

Повыполнять разные команды:

Показать ин-фу по ОС
```shell
uname -a
```

![alt text](./img/WTD%203.png)

```shell
cat /etc/os-release
```

![alt text](./img/WTD%204.png)

Диспетчер ресурсов
```shell
top
```

![alt text](./img/WTD%205.png)

```shell
tree
```

![alt text](./img/WTD%206.png)

Обновить источники приложений
```shell
apk update && apk upgrade
```

![alt text](./img/WTD%207.png)

Установить приложение
```shell
apk add fastfetch
```

![alt text](./img/WTD%208.png)

Запустить приложение
```shell
fastfetch
```

![alt text](./img/WTD%209.png)

Выйти из контейнера
```shell
exit
```

![alt text](./img/WTD%2010.png)

Результаты работы с проектом прислать в виде ссылки на `README.md` с оформленным в **Markdowd** текстом с скриншотами по примеру с **Nginx**

> Если вы обнаружили ошибку в этом тексте - сообщите пожалуйста автору!