# RiskPad MT5

**Manual Risk & Position Sizing Panel for MetaTrader 5**

![RiskPad MT5 cover](assets/riskpad-cover.png)

**[$5 Buy Now on Payhip](https://payhip.com/b/N7lsG)** · one-time purchase · instant `.ex5` download via PayPal or Credit/Debit Card

Live page: [https://munukr.github.io/RiskPad-mt5/](https://munukr.github.io/RiskPad-mt5/)

This repository is a public storefront landing page only. The compiled `.ex5` file is delivered automatically after purchase on Payhip.

---

## English

RiskPad MT5 is a manual trading and risk-sizing panel for MetaTrader 5. There are no automatic signals — the trader stays in full control of every entry.

### Features

- **Visual Stop-Loss:** drag the SL line directly on the chart with the mouse.
- **Exact position sizing:** risk a fixed dollar amount or % of current account balance.
- **Real cost awareness:** estimates round-trip broker commission from the last 30 days of closed trades on the symbol and reserves slippage automatically.
- **Instant 2R or 3R Take-Profit** calculation + live Candle Close countdown clock.
- **Resizable dark on-chart panel (S / M / L)** with pre-order broker `OrderCheck` validation.
- **Works on any MetaTrader 5 account and broker** — no account lock, no broker lock, no DLLs.

### Important notes

- Format: compiled `.ex5` file for MetaTrader 5 (38 KB).
- The on-chart panel interface and input parameters are in Russian (`Разрешить_открытие`, `Режим_риска`, `Величина_риска`, `Тейк_профит`).
- Safety default: `Разрешить_открытие` is `false` by default — switch it to `true` and enable Algo Trading in MT5 when ready to place trades.

### Installation

1. In MetaTrader 5, open `File → Open Data Folder` (`Файл → Открыть каталог данных`) and copy `RiskPad_MT5.ex5` into `MQL5/Experts/`.
2. In the Navigator window, right-click `Expert Advisors` (`Советники`) → `Refresh` (`Обновить`) and drag `RiskPad_MT5` onto your chart.
3. Enable `Algo Trading` (`Алгоритмическая торговля`), set `Разрешить_открытие = true`, and choose your risk mode (`РИСК_ДОЛЛАРЫ` or `РИСК_ПРОЦЕНТ_БАЛАНСА`), risk size (`Величина_риска`), and TP (`TP_2R` or `TP_3R`).

**Price:** $5 USD, one-time. [Buy on Payhip](https://payhip.com/b/N7lsG).

---

## Русский

**RiskPad MT5** — панель ручного управления риском и расчёта объёма позиции для MetaTrader 5.

RiskPad MT5 — панель ручной торговли и расчёта риска для MetaTrader 5. Автоматических сигналов нет: трейдер полностью контролирует каждый вход.

### Возможности

- **Визуальный Stop-Loss:** перетаскивайте линию SL прямо на графике мышью.
- **Точный расчёт объёма:** риск фиксированной суммой в долларах или процентом от текущего баланса счёта.
- **Учёт реальных издержек:** оценка комиссии брокера туда-обратно по закрытым сделкам символа за последние 30 дней и автоматический резерв на проскальзывание.
- **Мгновенный расчёт Take-Profit 2R или 3R** и живой таймер закрытия свечи.
- **Изменяемая тёмная панель на графике (S / M / L)** с проверкой заявки брокером через `OrderCheck` до отправки.
- **Работает на любом счёте и у любого брокера MetaTrader 5** — без привязки к счёту, без привязки к брокеру, без DLL.

### Важно

- Формат: скомпилированный файл `.ex5` для MetaTrader 5 (38 КБ).
- Интерфейс панели на графике и входные параметры на русском (`Разрешить_открытие`, `Режим_риска`, `Величина_риска`, `Тейк_профит`).
- Безопасность по умолчанию: `Разрешить_открытие` равно `false` — переключите на `true` и включите алгоритмическую торговлю в MT5, когда будете готовы открывать сделки.

### Установка

1. В MetaTrader 5 откройте `Файл → Открыть каталог данных` (`File → Open Data Folder`) и скопируйте `RiskPad_MT5.ex5` в `MQL5/Experts/`.
2. В окне Навигатор щёлкните правой кнопкой `Советники` (`Expert Advisors`) → `Обновить` (`Refresh`) и перетащите `RiskPad_MT5` на график.
3. Включите `Алгоритмическую торговлю` (`Algo Trading`), установите `Разрешить_открытие = true` и выберите режим риска (`РИСК_ДОЛЛАРЫ` или `РИСК_ПРОЦЕНТ_БАЛАНСА`), величину риска (`Величина_риска`) и TP (`TP_2R` или `TP_3R`).

**Цена:** $5 USD, разовая покупка. [Купить на Payhip](https://payhip.com/b/N7lsG).

Сайт: [https://munukr.github.io/RiskPad-mt5/](https://munukr.github.io/RiskPad-mt5/)
