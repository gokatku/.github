<p align="center">
  <a href="https://gokatku.com"><img src="https://gokatku.github.io/0x80a40401/assets/hero-0x80a40401.png" width="100%" alt="Го катку? - открытые инструменты диагностики сети для Xbox и PlayStation"></a>
</p>

<h1 align="center">Го катку? (gokatku.com)</h1>

<p align="center">
  Открытые инструменты диагностики сети для консолей Xbox и PlayStation из России:<br>
  живой статус публичных DNS из Москвы, проверка перехвата UDP/53 и IPv6, реестр провайдеров.
</p>

<p align="center">
  <a href="https://gokatku.com"><img src="https://img.shields.io/badge/site-gokatku.com-f97316" alt="gokatku.com"></a>
  <a href="https://gokatku.github.io/0x80a40401/"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fgokatku.com%2Fapi%2Fdns-board%3Fbadge%3D1" alt="Статус DNS из Москвы"></a>
  <a href="https://gokatku.com/about"><img src="https://img.shields.io/badge/docs-методика%20и%20контакты-2563eb" alt="О сервисе и методике"></a>
</p>

---

## Открытые проекты

- **[`gokatku/0x80a40401`](https://github.com/gokatku/0x80a40401)** (MIT) - живое табло публичных DNS для Xbox из Москвы (обновление каждые 6 часов в [`status.json`](https://gokatku.github.io/0x80a40401/status.json)), скрипты без прав администратора `probe.ps1` / `probe.sh` для поиска перехвата UDP/53 и IPv6, [методика проверок](https://github.com/gokatku/0x80a40401/blob/main/METHODOLOGY.md) и [реестр провайдеров РФ](https://github.com/gokatku/0x80a40401/blob/main/providers.md). Веб-версия: [gokatku.github.io/0x80a40401](https://gokatku.github.io/0x80a40401/).

## Основные разделы на gokatku.com

| Раздел | Что внутри |
|---|---|
| [О сервисе и методике](https://gokatku.com/about) | Кто делает Го катку?, как устроены московские замеры и как считается совместимость игр |
| [Какой DNS для Xbox работает сейчас](https://gokatku.com/kakoy-dns-dlya-xbox-rabotaet) | Проверка публичных DNS и нашего DNS из Москвы каждые 5 минут |
| [Проверка домашней сети](https://gokatku.com/proverka-seti) | Бесплатная диагностика без регистрации: провайдер, мобильный IP, IPv6 на устройстве, отклик и проверка порта 53 с ПК |
| [Разбор ошибки 0x80a40401](https://gokatku.com/0x80a40401) | Причина блока Xbox Live и пошаговое решение |
| [5 способов подключить консоль](https://gokatku.com/gaid) | Сравнение DNS, DoT/DoH, прокси для PS5, приложения и роутера OpenWrt |
| [Каталог игр для Xbox и PS5](https://gokatku.com/games) | Таблица совместимости игр с датой проверки и источниками |
| [Статус серверов сейчас](https://gokatku.com/status) | Официальный статус Microsoft и Sony плюс проверка входа из Москвы |
| [Роутер OpenWrt](https://gokatku.com/openwrt) | Пакет для роутеров OpenWrt 25.12+ для консолей, ПК, портативок и Smart TV |

## Принципы

- Проверяем только доступ к игровым серверам и платформам (Xbox Live, PSN, серверы издателей игр).
- Открытая методика замеров: резолв `xsts.auth.xboxlive.com`, проверка ASN и валидного TLS-сертификата Microsoft.
- Контакты: `hello@gokatku.com` · [gokatku.com/about](https://gokatku.com/about)
