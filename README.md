# Практична робота № 2

**Дисципліна:** Основи побудови інформаційних систем та мереж (ОК-13)

**Тема:** Структура повідомлень прикладного протоколу HTTP. Формування запиту вручну

| Поле | Значення |
|---|---|
| Студент (прізвище, ім'я, по батькові) | Марусич Артем Олександрович |
| Група | ІПЗ-2.01  |
| Номер варіанта | 19 |
| Індивідуальний домен | sumdu.edu.ua |
| «Чужий» домен для завдання A.3.1 (варіант ± 20) | nure.ua |
| Середовище виконання | windows 10 |
| Дата виконання | 13.12.2026 |

> Бланк заповнюють, не змінюючи структури розділів. Порожні заготовки блоків коду замінюють власними виводами. Позначки-підказки в кутових дужках вилучають.

---

## Частина A. Збір експериментальних даних

### Завдання A.1. Формування запиту вручну

**Команда:**

```
$d = "sumdu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET / HTTP/1.1`r`nHost: $d`r`nConnection: close`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
```

**Набраний запит:**

```
GET / HTTP/1.1
Host: sumdu.edu.ua
Connection: close
```

**Відповідь:**

```
HTTP/1.1 301 Moved Permanently
Date: Sun, 13 Dec 2026 11:59:13 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: close
Server-Timing: cfEdge;dur=2,cfOrigin;dur=0
Location: https://sumdu.edu.ua/
Speculation-Rules: "/cdn-cgi/speculation"
Report-To: {"group":"cf-nel","max_age":604800,"endpoints":[{"url":"https://a.nel.cloudflare.com/report/v4?s=gzcXfPyEh0iZyE5yaqNxyJKFlgR0OtbTs9Z%2F6uMbdIDnpGMz%2F4iKeeAnRcZIvzbEUdnrLVRMgVgXzbH5gmrWWEcoqfnWgiAVnKRgfxpdbd%2F8UI2v5Y%2FzWeDvOljQ%2Fg%3D%3D"}]}
Nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}
Server: cloudflare
CF-RAY: a694cd2f89110247-WAW
alt-svc: h3=":443"; ma=86400
```
---

### Завдання A.2. Запит без поля `Host` у версії 1.1

**Команда:**

```
$d = "sumdu.edu.ua"
>> $c = New-Object System.Net.Sockets.TcpClient($d, 80)
>> $s = $c.GetStream()
>> $w = New-Object System.IO.StreamWriter($s)
>> $w.Write("GET / HTTP/1.1`r`nConnection: close`r`n`r`n")
>> $w.Flush()
>> (New-Object System.IO.StreamReader($s)).ReadToEnd()
>> $c.Close()
```

**Вивід:**

```
HTTP/1.1 400 Bad Request
Server: cloudflare
Date: Sun, 13 Dec 2026 12:04:38 GMT
Content-Type: text/html
Content-Length: 155
Connection: close
CF-RAY: --
<html>
<head><title>400 Bad Request</title></head>
<body>
<center><h1>400 Bad Request</h1></center>
<hr><center>cloudflare</center>
</body>
</html>
```

---

### Завдання A.3. Вплив поля `Host` на відповідь сервера

#### A.3.1. Чуже доменне ім'я в полі `Host`

**Команда:**

```
$d = "sumdu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET / HTTP/1.1`r`nHost: nure.ua`r`nConnection: close`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
```

**Вивід:**

```
HTTP/1.1 409 Conflict
Date: Sun, 13 Dec 2026 12:53:41 GMT
Content-Type: text/plain; charset=UTF-8
Content-Length: 17
Connection: close
Cache-Control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Referrer-Policy: same-origin
X-Frame-Options: SAMEORIGIN
Server: cloudflare
CF-RAY: a6951cf60df645e5-WAW

error code: 1001
```

#### A.3.2. Неіснуюче ім'я в полі `Host`

**Команда:**

```
$d = "sumdu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET / HTTP/1.1`r`nHost: opism-pr02.invalid`r`nConnection: close`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
```

**Вивід:**

```
HTTP/1.1 409 Conflict
Date: Sun, 13 Dec 2026 12:11:54 GMT
Content-Type: text/plain; charset=UTF-8
Content-Length: 17
Connection: close
Cache-Control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Referrer-Policy: same-origin
X-Frame-Options: SAMEORIGIN
Server: cloudflare
CF-RAY: a694dfc0bf67736b-WAW

error code: 1001
```

#### A.3.3. Запит без поля `Host` у версії 1.0

**Команда:**

```
$d = "sumdu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET / HTTP/1.0`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
```

**Вивід:**

```
HTTP/1.1 403 Forbidden
Date: Sun, 13 Dec 2026 12:13:24 GMT
Content-Length: 57
Connection: close
Cache-Control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Referrer-Policy: same-origin
Expires: Thu, 01 Jan 1970 00:00:01 GMT
CF-RAY: a694e1f4fc89d565-WAW
```

Зведення результатів наведено в **Додатку Д**.

---

### Завдання A.4. Два запити в одному з'єднанні

**Команда:**

```
$d = "sumdu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET /opism-pr02-12345 HTTP/1.1`r`nHost: $d`r`n`r`nGET / HTTP/1.1`r`nHost: $d`
r`nConnection: close`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
```

**Вивід:**

```
HTTP/1.1 301 Moved Permanently
Date: Sun, 13 Dec 2026 12:14:32 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: keep-alive
Server-Timing: cfEdge;dur=2,cfOrigin;dur=0
Location: https://sumdu.edu.ua/opism-pr02-12345
Speculation-Rules: "/cdn-cgi/speculation"
Report-To: {"group":"cf-nel","max_age":604800,"endpoints":[{"url":"https://a.nel.cloudflare.com/report/v4?s=m%2BbqrYXg7ppm3HIq1wnRVlREGAdyh1RnLSFABX%2BJH24l76seL4marflF%2Ff%2FrAxoQR%2Fc2zy%2B2PTkZ4M9v5gWtU18UdFbJtNVe3aB8nCj73fBktewuVX5JtYysENOlyQ%3D%3D"}]}
Nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}
Server: cloudflare
CF-RAY: a694e39c7d3e23b0-WAW
alt-svc: h3=":443"; ma=86400

338
<html>
<head><title>301 Moved Permanently</title></head>
<body><a href="https://sumdu.edu.ua/cdn-cgi/content?id=0u2dszes4dvsXU68aYkwQXsgwq3jCEbxBEE3nrK7Lhc-1797164072.396052-1.2.1.1-9JcFm1O9TnjOeMnE5q_ozp9y3pBXKWIzwP8MkUfepLcwphDJzII9z3Dcd9g5_nJd" aria-hidden="true" rel="nofollow noopener" style="display: none !important; visibility: hidden !important"></a>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon='{"version":"2024.11.0","token":"b27f9af4dd7144ee8b8ea9d9f77fcd5f","spa":2}' crossorigin="anonymous"></script>
</body>
</html>

0

HTTP/1.1 301 Moved Permanently
Date: Sun, 13 Dec 2026 12:14:32 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: close
Server-Timing: cfEdge;dur=2,cfOrigin;dur=0
Location: https://sumdu.edu.ua/
Speculation-Rules: "/cdn-cgi/speculation"
Report-To: {"group":"cf-nel","max_age":604800,"endpoints":[{"url":"https://a.nel.cloudflare.com/report/v4?s=pkONb3qHrCBvbeHyTuf9l9xyCmmnDXdu%2FlYiN4LLin2geTsWW3NUyu%2F3vam1GJYpnHod6CRd1rYKgXhwYREFfew4IlZFB1EaXaAFpqeTKPK%2BpqOYVP7fBTjWhpgqAA%3D%3D"}]}
Nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}
Server: cloudflare
CF-RAY: a694e39c7d5c23b0-WAW
alt-svc: h3=":443"; ma=86400

339
<html>
<head><title>301 Moved Permanently</title></head>
<body><a href="https://sumdu.edu.ua/cdn-cgi/content?id=tbfzlQ.PsTukc2SRm_K4gmv.NDnNolip0Nc4uQ2NL_M-1797164072.4008508-1.2.1.1-7fNPhtZHBSM4j4hQ19Tk43iAGr78V6RGtaCnAPvXY6WL3rm_EvvnoCOgD9CFHI.K" aria-hidden="true" rel="nofollow noopener" style="display: none !important; visibility: hidden !important"></a>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon='{"version":"2024.11.0","token":"b27f9af4dd7144ee8b8ea9d9f77fcd5f","spa":2}' crossorigin="anonymous"></script>
</body>
</html>

0
```

**Кількість отриманих відповідей:** 2 

**Коди стану отриманих відповідей:** HTTP/1.1 301 Moved Permanently | HTTP/1.1 301 Moved Permanently

---

### Завдання A.5. Запит за допомогою клієнтської програми

**Команда:**

```
 curl -v --http1.1 http://sumdu.edu.ua/ -o /dev/null
```

**Вивід:**

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host sumdu.edu.ua:80 was resolved.
* IPv6: (none)
* IPv4: 104.26.12.228, 104.26.13.228, 172.67.75.53
*   Trying 104.26.12.228:80...
* Connected to sumdu.edu.ua (104.26.12.228) port 80
* using HTTP/1.x
> GET / HTTP/1.1
> Host: sumdu.edu.ua
> User-Agent: curl/8.13.0
> Accept: */*
>
* Request completely sent off
< HTTP/1.1 301 Moved Permanently
< Date: Sun, 13 Dec 2026 12:20:23 GMT
< Content-Type: text/html; charset=UTF-8
< Transfer-Encoding: chunked
< Connection: keep-alive
< Location: https://sumdu.edu.ua/
< Speculation-Rules: "/cdn-cgi/speculation"
< Report-To: {"group":"cf-nel","max_age":604800,"endpoints":[{"url":"https://a.nel.cloudflare.com/report/v4?s=FMfGkg0h30jlpOhdj9PgDA63v9%2FvLmZdFdRM05%2B%2B4kUXCd6jEP8wbCMsD1HeDZBM3zq%2F3L1rm4l7Qgz9YbWvGHOvekiBZQyymneOdTiJodML5XjSk3QftyT2EQPcYw%3D%3D"}]}
< Nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}
< Server: cloudflare
< CF-RAY: a694ec2c9e327098-WAW
< alt-svc: h3=":443"; ma=86400
<
{ [476 bytes data]
Warning: Failed to open the file /dev/null: No such file or directory
* client returned ERROR on write of 464 bytes
* Failed reading the chunked-encoded stream
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
* closing connection #0
curl: (23) client returned ERROR on write of 464 bytes
```

---

### Завдання A.6. Запит через захищене з'єднання

**Набраний запит:**

```
nc -C sumdu.edu.ua 80
GET / HTTP/1.1
Host: sumdu.edu.ua
```

**Вивід:**

```
HTTP/1.1 301 Moved Permanently
Date: Sun, 13 Dec 2026 12:33:43 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: keep-alive
Server-Timing: cfEdge;dur=11,cfOrigin;dur=0
Location: https://sumdu.edu.ua/
Speculation-Rules: "/cdn-cgi/speculation"
Report-To: {"group":"cf-nel","max_age":604800,"endpoints":[{"url":"https://a.nel.cloudflare.com/report/v4?s=1gG7XRH%2Bw3fSRsch0IjClUyXsxM3oKc%2FxBAwzNz8WtbCzi8Z8J2N8zW5CjSJ5SEPR4%2FKurWJrbWSudo5or9iGR3htNhZsFb%2FJF3%2F2KeO8x1kztPg2kDM5tpb%2BnmpBA%3D%3D"}]}
Nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}
Server: cloudflare
CF-RAY: a694ffa4797af2c0-FRA
alt-svc: h3=":443"; ma=86400

339
<html>
<head><title>301 Moved Permanently</title></head>
<body><a href="https://sumdu.edu.ua/cdn-cgi/content?id=ryyL_c8SwB3dmyD12HrKoadv_2PkSlaAQHH03Y9NQ_4-1797165223.3415272-1.2.1.1-pJKDoEAXWPpMTRfAlCiLjXfxI.wdu2K38CE_DXNKk8S4reeP6PEF3nwVSo1KHnZU" aria-hidden="true" rel="nofollow noopener" style="display: none !important; visibility: hidden !important"></a>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon='{"version":"2024.11.0","token":"b27f9af4dd7144ee8b8ea9d9f77fcd5f","spa":2}' crossorigin="anonymous"></script>
</body>
</html>
```

---

## Частина B. Розбір полів заголовка

Розбирається відповідь, отримана в завданні A.1.

**Загальна кількість полів заголовка у відповіді:**

| № | Поле заголовка | Значення | Призначення (власне формулювання) | Походження: сервер / проміжний вузол / не визначено | Обґрунтування |
|---|---|---|---|---|---|
| 1 | Date | Sun, 13 Dec 2026 11:59:13 GMT | Фіксує дату та час формування відповіді в UTC. | Проміжний вузол | Генерується крайовим вузлом Cloudflare. |
| 2 | Content-Type | text/html; charset=UTF-8 | Вказує HTML-формат тіла відповіді та кодування UTF-8. | Сервер | Визначає тип вмісту сторінки редиректу. |
| 3 | Transfer-Encoding | chunked | Повідомляє про передачу тіла відповіді фрагментами. | Проміжний вузол | Керує потоковою передачею в HTTP/1.1 на вузлі Cloudflare. |
| 4 | Connection | close | Вказує закрити з'єднання після завершення відповіді. | Проміжний вузол | Регулює життєвий цикл з'єднання на крайовому вузлі. |
| 5 | Server-Timing | cfEdge;dur=2,cfOrigin;dur=0 | Передає час обробки запиту на краю мережі та витоку. | Проміжний вузол | Метрики cfEdge і cfOrigin належать інфраструктурі Cloudflare. |
| 6 | Location | https://sumdu.edu.ua/ | Задає адресу для перенаправлення при статусі 301. | Сервер | Визначає цільовий URL редиректу ресурсу. |
| 7 | Speculation-Rules | "/cdn-cgi/speculation" | Вказує шлях до правил попереднього завантаження. | Проміжний вузол | Шлях /cdn-cgi/ є службовим маршрутом Cloudflare. |
| 8 | Report-To | (https://a.nel.cloudflare.com/report/v4)... | Задає групу, строк дії та endpoint для звітів про помилки. | Проміжний вузол | Використовує групу cf-nel і сервіс звітності Cloudflare. |
| 9 | Nel | {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800} | Налаштовує політику Network Error Logging. | Проміжний вузол | Пов'язаний із групою cf-nel у системі Cloudflare. |
| 10 | Server | cloudflare | Вказує платформу/сервер, який віддав відповідь. | Проміжний вузол | Позначає обробку запиту через мережу Cloudflare. |
| 11 | CF-RAY | a694cd2f89110247-WAW | Унікальний ID запиту та код датацентру Cloudflare. | Проміжний вузол | Створюється вузлом Cloudflare (WAW — Варшава). |
| 12 | alt-svc | h3=":443"; ma=86400 | Повідомляє про підтримку HTTP/3 на порту 443. | Проміжний вузол | Оголошується крайовим вузлом Cloudflare. |

> Рядок наводять на кожне поле, яке реально надійшло. Зайві рядки вилучають, за потреби додають нові. Поле, походження якого встановити не вдалося, зазначають із позначкою «не визначено» та поясненням утруднення.

---


## Частина D. Висновки

Обсяг — 150–300 слів. Висновки спираються на власні спостереження.

**D.1.** Що з поведінки сервера виявилося неочевидним або несподіваним. Конкретно, з посиланням на рядок виводу.

Статус 409 Conflict та error code: 1001 для неіснуючого домену в Host, замість очікуваного 400 Bad Request або 404 Not Found.

**D.2.** Яке з полів заголовка викликало найбільше утруднення при визначенні походження (частина B) та з якої причини.

Таких не було.

**D.3.** Яке питання залишилося без відповіді після виконання роботи.

Так і не зрозумів що за рядок X-Frame-Options: SAMEORIGIN (у завданні A.3.1)

---

## Контрольні питання

**1.** У завданні A.1 сервер не надсилав відповіді, доки не було введено порожній рядок. Чим це зумовлено?

У HTTP порожній рядок (\r\n\r\n) означає, що заголовки запиту закінчилися. Поки його немає, сервер думає, що клієнт ще дописує заголовки, і чекає в межах відкритого TCP-з'єднання.

**2.** Порівняйте результати завдань A.1, A.2 та A.3.1–A.3.3 (таблиця Додатка Д). За яких значень поля `Host` і за якої версії протоколу сервер обслуговує запит, а за яких — ні? Яку задачу розв'язує поле `Host`? Відповідь має посилатися на конкретні рядки ваших виводів.

A.1 (HTTP/1.1, Host: sumdu.edu.ua): усе пройшло нормально, сервер відповів редиректом HTTP/1.1 301 Moved Permanently на [https://sumdu.edu.ua/](https://sumdu.edu.ua/).
A.2 (HTTP/1.1, без Host): помилка HTTP/1.1 400 Bad Request, бо в HTTP/1.1 заголовок Host обов'язковий.
A.3.1 (HTTP/1.1, Host: nure.ua): помилка HTTP/1.1 409 Conflict (error code: 1001), бо ми підключилися до IP-адреси sumdu.edu.ua, а в Host підсунули чужий домен nure.ua - Cloudflare не зміг їх зв'язати.
A.3.2 (HTTP/1.1, Host: opism-pr02.invalid): така сама помилка HTTP/1.1 409 Conflict (error code: 1001), бо такого домену не існує в налаштуваннях.
A.3.3 (HTTP/1.0, без Host): отримали HTTP/1.1 403 Forbidden - сервер/вузол заблокував старий запит без вказаного хоста.

**3.** Скільки відповідей надійшло у завданні A.4 і з якими кодами стану? Чи залежить відповідь сервера на порту 80 від запитаного шляху — і що це говорить про роль цього сервера? Якщо надійшла одна відповідь, знайдіть у ній поле заголовка, яке це пояснює, або зазначте, що такого поля немає. Якщо надійшло дві — що це означає для клієнтської програми, яка завантажує сторінку з великою кількістю вкладених ресурсів?

Прийшло 2 відповіді, обидві з кодом HTTP/1.1 301 Moved Permanently. 
Вплив шляху: по суті не впливає - чи сторінка існує чи вигадана, порт 80 не перевіряє її наявність, а просто перенаправляє на ту саму адресу, тільки через https://. Це означає, що на 80-му порту стоїть звичайний редиректор з HTTP на HTTPS.
Що це дає клієнту: те, що прийшли дві відповіді поспіль в одному з'єднанні (Connection: keep-alive у першій відповіді), означає, що браузеру не треба щоразу відкривати нове TCP-з'єднання для кожної картинки, стилю чи скрипта на сторінці. Він качає все по черзі через одне з'єднання - це економить час і ресурси.

**4.** Які поля заголовка програма `curl` додала самостійно (завдання A.5)? Ці поля не є обов'язковими — сервер відповів і без них у завданні A.1. З якою метою їх додано?

curl сам додав два рядки:

User-Agent: curl/8.13.0 - каже серверу, хто саме робить запит (яка програма і версія).

Accept: */* - каже серверу, що клієнт готовий прийняти дані будь-якого формату (HTML, картинку, текст тощо).

**5.** За якими ознаками у вашому виводі виявляється присутність проміжного вузла? Якщо таких ознак не виявлено, поясніть, що з цього випливає.

Перед сайтом стоїть Cloudflare (CDN / зворотний проксі)
Server: cloudflare — прямо вказано ім'я проксі.

**6.** Три рядки, про які не йшлося на лекції, наведено в **Додатку В**.

---

## Додаток В. Відповіді на питання 6

| № | Рядок виводу | Джерело (номер завдання) |
|---|---|---|
| 1 | Server-Timing: cfEdge;dur=2,cfOrigin;dur=0 | A.1 |
| 2 | Speculation-Rules: "/cdn-cgi/speculation" | A.1 |
| 3 | alt-svc: h3=":443"; ma=86400 | A.1 |

# Додаток Д. Зведення результатів завдання A.3

**Вузол, з яким установлювалося з'єднання (у всіх пробах однаковий):**

| Проба | Значення поля `Host` | Версія | Код стану | Обсяг тіла відповіді | Збігається з A.1 (так / ні) |
|---|---|---|---|---|---|
| A.1 (вихідна) | `sumdu.edu.ua` | 1.1 | `301` | не зазначено (`Transfer-Encoding: chunked`) | — |
| A.2 | поле відсутнє | 1.1 | `400` | `155` байтів (`Content-Length: 155`) | ні |
| A.3.1 | `nure.ua` | 1.1 | `409` | `17` байтів (`Content-Length: 17`, `error code: 1001`) | ні |
| A.3.2 | `opism-pr02.invalid` | 1.1 | `409` | `17` байтів (`Content-Length: 17`, `error code: 1001`) | ні |
| A.3.3 | поле відсутнє | 1.0 | `403` | `57` байтів (`Content-Length: 57`) | ні |

**Висновок за таблицею:** У всіх пробах підключення йшло до `sumdu.edu.ua` (порт 80), а змінювалися версія HTTP (`1.1` або `1.0`) і наявність/значення заголовка `Host`. Коректний запит HTTP/1.1 із `Host: sumdu.edu.ua` (A.1) отримав `301 Moved Permanently` для перенаправлення на HTTPS. Відсутність `Host` у HTTP/1.1 дала `400 Bad Request` (A.2), а підстановка чужого (`nure.ua`) або неіснуючого (`opism-pr02.invalid`) хоста - `409 Conflict` з `error code: 1001` (A.3.1, A.3.2). Запит HTTP/1.0 без `Host` завершився статусом `403 Forbidden` (A.3.3), тож жодна з проб A.2–A.3.3 не збіглася з вихідною відповіддю A.1.

---

## Декларування використання технологій штучного інтелекту

Для цієї роботи встановлено **рівень Р3 — ШІ як співвиконавець**.

Виводи команд частини A не можуть бути згенеровані та мають бути отримані внаслідок фактичного виконання команд.

**Чи використовувалися технології ШІ під час виконання роботи:** <ні>
