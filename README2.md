# Windows Active Directory + Group Policy Lockdown Lab

## Цель работы

В данной лабораторной работе была развернута базовая корпоративная инфраструктура Microsoft Active Directory с централизованным управлением пользователей через Group Policy Objects (GPO).

Были изучены:

- установка ролей Active Directory Domain Services (AD DS);
- настройка Domain Controller;
- создание домена `corp.local`;
- подключение Windows клиента в домен;
- создание Organizational Units (OU);
- создание доменных пользователей;
- создание и применение Group Policy Objects;
- ограничение пользователя через GPO;
- настройка Folder Redirection;
- централизованное хранение документов;
- проверка применения политик через `gpupdate`, `gpresult` и `RSOP`.

---

# Используемые технологии

| Технология | Назначение |
|---|---|
| Active Directory Domain Services (AD DS) | Доменная инфраструктура Windows |
| DNS | Разрешение имён внутри домена |
| Group Policy | Централизованное управление |
| OU (Organizational Unit) | Организация объектов домена |
| Folder Redirection | Централизованное хранение данных |
| gpupdate | Принудительное обновление политик |
| gpresult | Проверка применённых GPO |
| RSOP | Анализ Resultant Set of Policy |
| Windows Server | Domain Controller |
| Windows 11 | Domain Client |

---

# Что такое Active Directory

Active Directory (AD) — это централизованная система управления:

- пользователями;
- компьютерами;
- группами;
- политиками безопасности;
- доступом к ресурсам.

AD используется практически во всех enterprise инфраструктурах.

---

# Что такое Group Policy

Group Policy Object (GPO) — механизм централизованного управления Windows системами.

Позволяет:

- запрещать доступ к CMD;
- запрещать Control Panel;
- менять wallpaper;
- настраивать firewall;
- управлять USB;
- разворачивать software;
- централизованно применять security settings.

---

# Архитектура лаборатории

```text
Domain Controller:
DC01.corp.local

Domain:
corp.local

Client:
Windows 11 Workstation

OU:
IT
Workstations

GPO:
Corp_Client_Lockdown
```

---

# Установка ролей AD DS и DNS

На Windows Server были установлены:

- Active Directory Domain Services
- DNS Server
- File and Storage Services

После установки сервер был повышен до Domain Controller.

![1](images2/1.jpg)

---

# Создание домена corp.local

После установки AD DS был создан домен:

```text
corp.local
```

Проверка отображения домена в Active Directory Users and Computers.

![2](images2/2.jpg)

---

# Создание Organizational Units (OU)

Были созданы OU:

- IT
- Workstations

OU используются для:

- разделения объектов;
- применения разных GPO;
- делегирования управления.

![3](images2/3.jpg)

---

# Создание GPO

Был создан GPO:

```text
Corp_Client_Lockdown
```

GPO использовался для применения ограничений к пользователям домена.

![4](images2/4.jpg)

---

# Настройка Folder Redirection

Была настроена централизованная переадресация папки Documents.

Путь хранения:

```text
\\DC01\Docs
```

Настройки Folder Redirection:

- Basic redirect
- отдельная папка для каждого пользователя

![5](images2/5.jpg)

---

# Настройки Folder Redirection Policy

Политика была настроена на:

```text
Leave the folder in the new location when policy is removed
```

Это позволяет сохранить пользовательские данные на сервере даже после удаления политики.

![6](images2/6.jpg)

---

# Создание доменных пользователей

В OU `IT` были созданы пользователи домена.

![7](images2/7.jpg)

---

# Настройка Interactive Logon Banner

Через GPO был настроен security banner.

Title:

```text
AUTHORIZED ACCESS ONLY
```

![8](images2/8.jpg)

---

# Настройка Warning Message

Текст предупреждения:

```text
Unauthorized access is prohibited and monitored.
```

Данный banner используется в enterprise средах как legal warning.

![9](images2/9.jpg)

---

# Проверка сетевых настроек клиента

На клиенте был проверен DNS сервер.

DNS:

```text
10.0.2.6
```

Это IP Domain Controller.

![10](images2/10.jpg)

---

# Подключение клиента в домен

Windows 11 клиент был подключён в домен:

```text
corp.local
```

![11](images2/11.jpg)

---

# Успешный Join в домен

Система подтвердила успешное подключение к домену.

![12](images2/12.jpg)

---

# Проверка доменного пользователя

Через команду:

```powershell
whoami
```

было подтверждено:

```text
corp\a.ashurov
```

![13](images2/13.jpg)

---

# Обновление политик

Команда:

```powershell
gpupdate /force
```

использовалась для принудительного применения политик.

![14](images2/14.jpg)

---

# Проверка применения GPO

Команда:

```powershell
gpresult /r
```

использовалась для анализа применённых политик.

![15](images2/15.jpg)

---

# Проверка Link GPO к OU

GPO был успешно привязан к OU `IT`.

Link Enabled:

```text
Yes
```

![16](images2/16.jpg)

---

# Результат применения GPO

После применения политик:

- wallpaper был изменён;
- пользовательские ограничения начали работать;
- desktop был заблокирован.

![17](images2/17.jpg)

---

# Проверка Folder Redirection

Documents пользователя были перенаправлены на сервер:

```text
\\DC01\Docs\a.ashurov
```

Это подтверждает успешную работу Folder Redirection.

![18](images2/18.jpg)

---

# Проверка RSOP (Resultant Set of Policy)

RSOP подтвердил применение пользовательских политик.

Используется администраторами для:

- troubleshooting GPO;
- проверки inheritance;
- анализа конфликтов политик.

![19](images2/19.jpg)

---

# Что было реализовано

В данной лабораторной работе были реализованы:

- Domain Controller;
- Active Directory;
- DNS;
- Domain Join;
- OU structure;
- Domain Users;
- Group Policy;
- Folder Redirection;
- User Restrictions;
- Centralized Storage;
- Enterprise Lockdown Policies.

---

