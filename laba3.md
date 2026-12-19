# Лабораторная работа №3: Управление пакетами, системными службами и сетевыми настройками в Debian 13

**Выполнил:** Шелкунов Тимофей  

---

## Цель работы

Освоить управление пакетами через `apt` и автоматизацию их установки с помощью Bash-скриптов, научиться настраивать системные сервисы в `systemd` и задачи в `cron`, а также выполнить настройку статического IP-адреса и диагностику сети.

---

## Ход работы

### Этап 1. Настройка репозиториев и установка пакетов

1. **Проверка исходного файла репозиториев `/etc/apt/sources.list`:**
   ```bash
   cat /etc/apt/sources.list
   ```
  <img width="740" height="495" alt="Снимок экрана (32)" src="https://github.com/user-attachments/assets/1bd0fbdd-84b6-44d2-a50b-9f77091704f4" />

2. **Подключение зеркала Яндекса (`http://mirror.yandex.ru/debian`) и обновление списка пакетов:**
   ```bash
   apt update
   ```
  <img width="740" height="487" alt="Снимок экрана (33)" src="https://github.com/user-attachments/assets/ec357ea3-43a3-48ae-9f08-5f2b34818510" />
  
3. **Установка пакетов (`vim`, `curl`, `net-tools`, `apache2`) и проверка их наличия:**
   ```bash
   apt install -y vim curl net-tools apache2
   which vim curl ifconfig apache2
   ```
  <img width="739" height="487" alt="Снимок экрана (34)" src="https://github.com/user-attachments/assets/356e8dae-f5f0-4149-89ad-d3cb7ad3e0c6" />

4. **Создание и запуск скрипта автоматической установки `~/lab3/install_packages.sh`:**
   ```bash
   #!/bin/bash
   if [ "$EUID" -ne 0 ]; then
       echo "Запустите скрипт с правами root."
       exit 1
   fi

   echo "Обновление списка пакетов..."
   apt update -y

   PACKAGES="vim curl net-tools apache2"
   echo "Установка пакетов: $PACKAGES"
   apt install -y $PACKAGES

   echo "Готово!"
   ```
   Проверка прав, содержимого и тестовый запуск скрипта:
   ```bash
   ls -la ~/lab3
   cat ~/lab3/install_packages.sh
   ```
   <img width="744" height="491" alt="Снимок экрана (35)" src="https://github.com/user-attachments/assets/65aa7877-63c5-4775-be18-4499cc055714" />
   
   ```bash
   cd ~/lab3
   ./install_packages.sh
   ```
   <img width="744" height="491" alt="Снимок экрана (36)" src="https://github.com/user-attachments/assets/cd272a17-3dc5-466b-b4d5-ff48ff42fbe6" />

---

### Этап 2. Управление сервисами (`systemd`) и планировщик `cron`

1. **Включение и проверка статуса служб `apache2` и `ssh`:**
   ```bash
   systemctl enable --now apache2
   systemctl enable --now ssh
   systemctl status ssh --no-pager
   ```
   Служба `ssh.service` активна (`active (running)`), добавлена в автозапуск (`enabled`) и слушает порт `22`.
   <img width="746" height="487" alt="Снимок экрана (37)" src="https://github.com/user-attachments/assets/6150c3fb-3b25-4d02-85d8-cb8299dd569e" />
2. **Проверка отключения и включения автозапуска `apache2`:**
   ```bash
   systemctl disable apache2
   systemctl is-enabled apache2
   systemctl enable apache2
   systemctl is-enabled apache2
   ```
   <img width="737" height="490" alt="Снимок экрана (38)" src="https://github.com/user-attachments/assets/d927c010-6b57-4fd2-a9fa-e8e275e80228" />

3. **Добавление ежедневного перезапуска `apache2` в 03:00 через `cron`:**
   ```bash
   (crontab -l 2>/dev/null; echo "0 3 * * * /usr/bin/systemctl restart apache2") | crontab -
   crontab -l
   ```
   <img width="741" height="488" alt="Снимок экрана (39)" src="https://github.com/user-attachments/assets/5f2167c3-7ec1-4dd4-b055-edfa48efd0d7" />

---

### Этап 3. Настройка статического IP-адреса

1. **Просмотр исходной конфигурации `/etc/network/interfaces` (DHCP):**
   ```bash
   nano /etc/network/interfaces
   ```
  <img width="744" height="486" alt="Снимок экрана (40)" src="https://github.com/user-attachments/assets/31986d62-5db0-416b-a1e1-1a947ed3ccbe" />

2. **Настройка статического IP `192.168.0.150/24` на интерфейсе `enp0s3`:**
   ```text
   auto lo
   iface lo inet loopback

   auto enp0s3
   iface enp0s3 inet static
       address 192.168.0.150
       netmask 255.255.255.0
       gateway 192.168.0.1
       dns-nameservers 8.8.8.8 1.1.1.1
   ```
   Перезапуск сети и проверка применённых настроек:
   ```bash
   systemctl restart networking
   cat /etc/network/interfaces
   ip a
   ```
   <img width="741" height="480" alt="Снимок экрана (41)" src="https://github.com/user-attachments/assets/6a8579fd-9970-41b1-ae95-8c7079c4ab91" />

3. **Прописывание DNS-серверов в `/etc/resolv.conf` и проверка связи:**
   ```bash
   cat << 'EOF' > /etc/resolv.conf
   nameserver 8.8.8.8
   nameserver 1.1.1.1
   EOF

   ping -c 4 8.8.8.8
   ping -c 4 ya.ru
   ```
   Обе проверки прошли без потерь (`0% packet loss`).
  <img width="741" height="480" alt="Снимок экрана (42)" src="https://github.com/user-attachments/assets/cf68c095-abe1-4eee-af31-6e654bb650fa" />

---

### Этап 4. Диагностика сети (`traceroute`, `ss`)

1. **Трассировка маршрута до `8.8.8.8`:**
   ```bash
   apt install -y traceroute
   traceroute -n -m 10 8.8.8.8
   ```
   Пакеты корректно проходят через шлюз `192.168.0.1` и узлы провайдера до серверов Google.
   <img width="741" height="484" alt="Снимок экрана (43)" src="https://github.com/user-attachments/assets/30faf8f0-16fe-467e-8b68-d54040b1f51e" />

2. **Проверка открытых портов и служб:**
   ```bash
   netstat -tulnp
   ss -tulnp
   ```
   В списке слушающих портов отображаются `sshd` (TCP `22`) и `apache2` (TCP `80`).
   <img width="735" height="484" alt="Снимок экрана (44)" src="https://github.com/user-attachments/assets/38a7b670-47cf-4117-8cd5-72e503af2211" />

---

## Вывод

В ходе работы на Debian 13 подключено дополнительное зеркало репозиториев и написан Bash-скрипт для автоматической установки пакетов. Настроено управление автозапуском служб `apache2` и `ssh` через `systemctl`, а также добавлена регулярная задача перезапуска веб-сервера в `cron`. Интерфейс `enp0s3` переведён с DHCP на статический адрес `192.168.0.150/24` с рабочим DNS в `/etc/resolv.conf`, что подтверждено диагностикой через `ping`, `traceroute` и `ss`.
