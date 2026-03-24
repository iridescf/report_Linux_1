## Part 1.
   * Вывод версии linux<br>
      ![версия linux](image/part1.png)<br>
## Part 2.
  * Команда создания пользователя<br>
      ![Новый пользователь](image/part2.1.png)<br>
  * Пользователь группы adm. Добавление `sudo usermod -a -G adm user1`<br>
      ![Группа](image/part2.3.png)<br>
  * Результат `cat image/etcimage/passwd`<br>
      ![Новый пользователь](image/part2.2.png)<br>
## Part 3.
1. Прописал имя в файле image/etcimage/hostname. Спомощью редактора nano, и sudo для получения прав.<br>
2. Перезаписал символьную ссылку `ln -sf image/usrimage/shareimage/zoneinfoimage/Europeimage/Moscow image/etcimage/localtime`
3. * Вывод названия сетевых интерфейсов<br>
      ![сетевые интерфейсы](image/part3.1.png)<br>
   * Интерфей lo (loopback)- витруальный интерфейс, существующий в Linux системах для обмена информацией разных приложений на одном компьютере.<br>
4. * Получение ip от DHCP-сервера<br>
      ![ip от DHCP-server](image/part3.2.png)<br>
   * DHCP (dynamic host configuration protocol) - протокол динамической настройки узла, существует для автоматического получения ip-адреса, данных о DNS-сервере и другие параметры сети.<br>
5. Внешний и внутренний ip-адреса<br>
   ![Внешний и внутренний ip-адреса](image/Part3.3.png)<br>
6. Задал статичный ip-адрес (адрес машины) `192.168.1.119` ip-адрес по умолчанию (gw) адрес роутера `192.168.1.254` <br> и DNS `1.1.1.1 8.8.8.8` . В файле конфигурации `image/etcimage/netplanimage/config.yaml` <br>
   ![статическая конфигурация](image/part3.4.png)<br>
7. Результаты после перезагрузки <br>
   * ip и gw <br>
      ![ip gw](image/part3.5.png)
   * DNS <br>
      ![DNS](image/part3.6.png)
8.  * Ping 1.1.1.1 <br>
      ![1.1.1.1](image/part3.7.png)
    * Ping ya.ru <br>
      ![ya.ru](image/part3.8.png)
## Part 4.
Результат повторного `apt upgrade`<br>
   ![обновление пакетов](image/Part4.png)
## Part 5.
   *  Sudo (Substitute User and do, дословно «подменить пользователя и выполнить») - позволяет выполнять команды от имени суперпользователя, то есть те команды на которые наложены ограничения доступа. <br>
   *  Измененный hostname <br>
      ![новый hostname](image/part5.png)<br>

## Part 6.
   * Запуск systemd-timesyncd командами <br>
      `systemctl enable systemd-timesyncd`<br>
      `systemctl start systemd-timesyncd`<br>
      ![синхр. времени](image/part6.png)
## Part 7.
1. * Редактор vim<br>
      ![vim](image/part7.1vim.png)<br>
   * Ввел в командном режиме `new test_vim.txt` для создания нового файла с таким названием. Для выхода с сохранением перешел в режим обычный и ввел `ZZ`.<br>
   * Редактор nano<br>
      ![nano](image/part7.1nano.png)<br>
   * Нажал `ctrl+s` для сохранения файла, ввел название. Нажал `ctrl+q` для выхода.<br>
   * Редактор joe<br>
      ![joe](image/part7.1joe.png)<br>
   * Нажал `ctrl+k-x` ввел название файла и редактор закрылся.<br>
2. * Редактор vim<br>
      ![vim2](image/part7.2vim.png)<br>
   * Для выхода без сохранением перешел в режим командный и ввел `q!`.<br>
   * Редактор nano<br>
      ![nano2](image/part7.2nano.png)<br>
   * Нажал `ctrl+q` для выхода, нажал `n` для выхода без сохранения.<br>
   * Редактор joe<br>
      ![joe2](image/part7.2joe.png)<br>
   * Нажал `ctrl+с` нажал `n` для выхода без сохранения.<br>
3. * Редактор vim поиск слова School<br>
![vim3](image/part7.3.1vim.png)<br>
   * Редактор vim замена слова School на abcd.<br>
      ![vim32](image/part7.3.2vim.png)<br>
   * Редактор nano поиск слова School. Для поиска `ctrl+w` <br>
      ![nano31](image/part7.3.1nano.png)<br>
   * Редактор nano замена слова School на abcd. Замена `ctrl+\`<br>
      ![nano32](image/part7.3.2nano.png)<br>
   * Редактор joe поиск слова School. Для поиска `ctrl+k+f` <br>
      ![joe3](image/part7.3.1joe.png)<br>
  Редактор joe замена слова School на abcd. Замена `ctrl+k+f` далее `R` для замены<br>
      ![joe32](image/part7.3.2joe.png)<br>
## Part 8.
1. Установка<br>
   ![ssh inst](image/part8.png)<br>
2. Автозапуск при старте системы<br>
   ![ssh start](image/part8.1.png)<br>
3. Установка порта 2022<br>
   ![ssh 2022](image/part8.2.png)<br>
4. Наличие процесса. Команда `ps` выводит процессы. Ключ `-A` выводет все процессы включая фоновые.
   ![ssh process](image/part8.3.png)<br>
5. * Результат `netstat -tan`<br>
      ![ssh netstat](image/part8.4.png)<br>
Ключи: t - выводит только порты tcp, a - все соеденения включая серверы, l - без преобразования ip адресов.<br>
* - Proto - Тип сокета. Распространенными типами являются TCP, UDP,Unix.<br>
  - Recv-Q - количество полученных пакетов в очереди.<br>
  - Send-Q - количество отправленных пакетов в очереди.<br>
  - Local Address – Адрес локальной машины и порта.<br>
  - Foreign Address – Адрес удаленного компьютера и порта.<br>
  - State - состояние сокета. Общие состояния: ESTAB (установлено), UNCONN (отключено), LISTEN (прослушивание), CLOSE-WAIT и SYN-SENT.<br>
  - 0.0.0.0 - представляет собой неизвестный IP-адрес или недопустимый IP-адрес. Кроме того, он также представляет маршрут по умолчанию.<br>
## Part 9.
1.  Команда top
    - uptime 8 минут
    - ползователь 1
    - загрузка системы за последние 15 минут 0.04
    - процесы 120
    - загрузка процесора 0.0
    - памяти используется 162.7 mib
    - по памяти 708
    - по процессору 1132
2. Команда htop<br>
   - отсортированному по PID, PERCENT_CPU, PERCENT_MEM, TIME;<br>
      ![PID](image/part9.png)<br>
      ![PERCENT_CPU](image/part9.1.png)<br>
      ![PERCENT_MEM](image/part9.2.png)<br>
      ![TIME](image/part9.3.png)<br>
   - отфильтрованному для процесса sshd.<br>
      ![процесса sshd](image/part9.4.png)<br>
   - с процессом syslog, найденным, используя поиск;<br>
      ![процессом syslog](image/part9.5.png)<br>
   - с добавленным выводом hostname, clock и uptime.<br>
      ![выводом hostname, clock и uptime](image/part9.6.png)<br>
## Part 10.
* Название диска: VBOX HARDDISK<br>
* Размер: 25 GiB<br>
* 52428800 количество секторов<br>
* swap размер 2G<br>
## Part 11.
1. * Информация о корневом разделе `/` команда `df`<br>
      - 11758760 размер раздела<br>
      -  5641552 занято<br>
      -  5498100 свободно<br>
      -  51% используется<br>
   * 1K-block – Размер раздела в блоках по 1 килобайту<br>
2. * Информация о корневом разделе `/` команда `df -Th`<br>
      - 12G размер раздела<br>
      -  5.4G занято<br>
      -  5.3G свободно<br>
      -  51% используется<br>
   * ext4 файловая система<br>
## Part 12.
1. Вывод размер папок /home, /var, /var/log (в байтах) флаг -b ломает чтото.<br>
   ![/home, /var, /var/log (в байтах)](image/part12.1.png)<br>
2. Вывод размер папок /home, /var, /var/log (в человекочитаемом виде).<br>
   ![/home, /var, /var/log (в человекочитаемом виде)](image/part12.2.png)<br>
3. Вывод размер всего содержимого в /var/log (не общее, а каждого вложенного элемента, используя *).<br>
   ![/var/log (не общее, а каждого вложенного элемента, используя *)](image/part12.3.png)<br>
## Part 13.
1. Вывод размер папки /home. Команда `ncdu /home`<br>
   ![Вывод размер папки /home](image/part13.1.png)<br>
2. Вывод размер папки /var. Команда `ncdu /var`<br>
   ![/var](image/part13.2.png)<br>
3. Вывод размер папки /var/log. Команда `ncdu /var/log`<br>
   ![/var/log](image/part13.3.png)<br>
## Part 14.
1. 22:07:24 Время последней авторизации пользователя philipp метод tty1.<br>
2. Сообщение о перезапуске SSHd<br>
   ![sshd restart](image/part14.1.png)<br>
## Part 15.
1. * Выполнение из `syslog`<br>
      ![крон работает](image/part15.1.png)<br>
   * Список текущих задач `crontab -l`<br>
      ![задачи крон](image/part15.2.png)<br>
2. Текущие задния<br>
   ![задачи крон после удаления](image/part15.3.png)<br>