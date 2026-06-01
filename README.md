# Звіт з налаштування Jenkins CI/CD

## Етап 1: Розгортання Jenkins та створення базової збірки

Починаємо з встановлення Jenkins в Docker-контейнері та перевірки працездатності. Створюємо найпростішу Freestyle-задачу.

**Встановлений Jenkins**
![Встановлений Jenkins](images/1.png)

**Перевірка SSH-з'єднання між контейнерами**
![SSH перевірка](images/2.png)

**Налаштування базового білду (Execute shell)**
![Базовий білд](images/3.png)

**Консольний вивід: успішне виконання тестової збірки**
![Console Output](images/4.png)

---

## Етап 2: Підготовка до деплою по SSH

Для того щоб Jenkins міг передавати файли на веб-сервер, встановлюємо плагін Publish Over SSH та налаштовуємо доступ.

**Встановлення плагіну Publish Over SSH**
![Publish Over SSH](images/5.png)

**Налаштування параметрів SSH-сервера у конфігурації Jenkins (Test: Success)**
![Налаштування SSH](images/6.png)

---

## Етап 3: Налаштування та перевірка деплою

Додаємо крок передачі файлів. Jenkins відправляє зібраний index.html на веб-сервер через SSH.

**Додавання кроку Send build artifacts over SSH**
![Send files over SSH](images/7.png)

**Консольний вивід: файл успішно передано по SSH**
![Console Output](images/8.png)

**Успішний деплой: сторінка завантажилась у браузері**
![Деплой у браузері](images/9.png)

---

## Етап 4: Інтеграція з системою контролю версій (GitHub)

Jenkins автоматично підтягує код з Git-репозиторію перед деплоєм. Налаштовуємо Deploy Key та Credentials.

**Додавання Deploy Key у налаштуваннях репозиторію GitHub**
![Deploy Key](images/10.png)

**Налаштування Credentials для підключення по SSH**
![Credentials](images/11.png)

**Вказування Repository URL та інтеграція Git із кроком деплою**
![Repository URL](images/12.png)

**Консольний вивід: успішне клонування та відправка файлів**
![Git clone + deploy](images/13.png)

---

## Етап 5: Pipeline as Code

Переходимо від Freestyle до Pipeline-формату для гнучкого контролю над CI/CD як кодом.

**Створення нового проекту формату Pipeline**
![Створення Pipeline](images/14.png)

**Stage View: етапи Checkout → Build → Deploy**
![Stage View](images/15.png)

**Консольний вивід Pipeline**
![Pipeline Output](images/16.png)
