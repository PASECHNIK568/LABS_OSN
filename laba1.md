# Лабораторная работа №1. Установка и настройка Debian в VirtualBox

**Выполнил:** Шелкунов Тимофей

## Цель работы
Установить среду виртуализации Oracle VirtualBox, развернуть и настроить операционную систему Debian 13, выполнить настройку сети в режимах NAT и «Сетевой мост» (Bridged), обновить систему и настроить удалённый доступ по протоколу SSH (по паролю и по SSH-ключу).

---

## 1. Установка VirtualBox и создание виртуальной машины

На основную ОС Windows установлен гипервизор **Oracle VirtualBox 7.2.24 (amd64)**.

<img width="619" height="491" alt="Снимок экрана (3)" src="https://github.com/user-attachments/assets/023b8d2c-86fe-480b-b2bc-86f114db1241" />

Создана виртуальная машина **Debian-Laba1** со следующими параметрами:
- **Операционная система:** Debian 13 Trixie (64-bit)
- **Оперативная память:** 4096 МБ
- **Процессоры:** 2
- **Жёсткий диск:** `Debian-Laba1.vdi` (30,00 ГБ)
- **Установочный образ:** `debian-13.8.0-amd64-netinst.iso`
- **Сеть (по умолчанию):** Intel PRO/1000 MT Desktop (NAT)

<img width="1920" height="1013" alt="Снимок экрана (8)" src="https://github.com/user-attachments/assets/fc6b43e1-c56c-40d9-8807-3ea47a7e99ee" />

---

## 2. Установка Debian и графической оболочки GNOME

Выполнена установка ОС Debian 13 с учётными записями суперпользователя (`root`) и обычного пользователя `timofey`, а также установлено графическое окружение рабочего стола **GNOME** (`task-gnome-desktop`). После перезагрузки виртуальная машина загрузилась в графический экран входа.

<img width="1920" height="1013" alt="Снимок экрана (12)" src="https://github.com/user-attachments/assets/c6a2d1c7-add5-4d86-91df-1619cb3138b8" />

---

## 3. Настройка сети и обновление системы

### 3.1. Режим NAT
Для первого сетевого адаптера выбран режим **NAT**. В этой конфигурации виртуальная машина получает доступ в интернет через хост-систему.

<img width="1128" height="655" alt="Снимок экрана (14)" src="https://github.com/user-attachments/assets/6bb04b0c-e25c-4c01-adb4-14f05c0c40f4" />

### 3.2. Режим Сетевой мост (Bridged)
Первый сетевой адаптер переключён в режим **Сетевой мост** с привязкой к беспроводному адаптеру хоста (`MediaTek Wi-Fi 6E MT7922 160MHz Wireless LAN Card`).

<img width="1134" height="645" alt="Снимок экрана (15)" src="https://github.com/user-attachments/assets/54538c46-c6f7-4b7b-97f7-cebd30889499" />

### 3.3. Обновление системы
В терминале от имени суперпользователя (`root`) выполнены команды обновления списков пакетов и системы. Команды успешно обратились к сетевым репозиториям Debian (`deb.debian.org`, `security.debian.org`), все пакеты оказались в актуальном состоянии (`Обновлено 0 пакетов, установлено 0 новых пакетов`).

```bash
su -
apt-get update
apt-get upgrade -y
```

<img width="759" height="491" alt="Снимок экрана (16)" src="https://github.com/user-attachments/assets/76a52468-ed96-4926-82ee-6dcd505dc8b1" />

---

## 4. Настройка удалённого доступа по SSH

### 4.1. Установка SSH-сервера и получение IP-адреса
В Debian установлен пакет `openssh-server`.

```bash
apt-get install -y openssh-server
```

<img width="751" height="491" alt="Снимок экрана (17)" src="https://github.com/user-attachments/assets/1add4193-243a-4ece-beb7-6e64488aeb1f" />

После выхода из учётной записи `root` с помощью команды `ip a` определён локальный IP-адрес виртуальной машины в режиме «Сетевой мост» на интерфейсе `enp0s3`: **`192.168.0.111`**.

```bash
exit
ip a
```

<img width="761" height="477" alt="Снимок экрана (18)" src="https://github.com/user-attachments/assets/6240a884-2443-4a89-be38-69cf26206f45" />

### 4.2. Подключение по паролю
С основного компьютера (Windows PowerShell) выполнено подключение к виртуальной машине по SSH с вводом пароля пользователя `timofey`.

```powershell
ssh timofey@192.168.0.111
```

<img width="1192" height="419" alt="Снимок экрана (21)" src="https://github.com/user-attachments/assets/d0f684f2-e050-462f-8182-4107b0ad216d" />

### 4.3. Подключение по SSH-ключу (Ed25519)
Публичный ключ `id_ed25519.pub` скопирован с Windows на виртуальную машину в файл `~/.ssh/authorized_keys` с настройкой прав доступа, после чего выполнено повторное подключение по SSH без запроса пароля.

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | ssh timofey@192.168.0.111 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && tr -d '\r' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
ssh timofey@192.168.0.111
```

<img width="1467" height="379" alt="Снимок экрана (23)" src="https://github.com/user-attachments/assets/a7063d30-1785-424a-ba05-c1187fd60069" />
---

## Вывод
В ходе практической работы в Oracle VirtualBox была установлена и настроена ОС Debian 13 с графическим окружением GNOME, настроена сеть в режимах NAT и «Сетевой мост» и актуализированы пакеты системы (`apt-get update` / `upgrade`). Также установлен `openssh-server`, настроено удалённое подключение по SSH из Windows PowerShell сначала по паролю, а затем по ключу Ed25519 без ввода пароля — все поставленные задачи выполнены, базовые навыки администрирования Linux и настройки защищённого удалённого доступа закреплены.
