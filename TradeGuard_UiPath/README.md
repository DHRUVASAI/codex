# TradeGuard prototype

This folder contains an **offline browser prototype** of the trading discipline guardrail. It makes no broker connection and sends no orders.

## Run it

1. Open `Simulator/demo_broker.html` in Chrome or Edge. No server or market session is needed.
2. Click **Load Data/config.json** and choose this folder's `Data/config.json`. The prototype uses its fee rates and guardrail limits.
3. Use the scenario buttons to trigger a guardrail. The demo lock disables its controls and displays a 30-second countdown. The browser prototype lock is a demonstration; it does not lock Windows or another trading application.
4. Click **Download audit CSV** to export the demo breach records.

## Two-minute demo

1. Reset the scenario and load `Data/config.json`.
2. Click **Load daily-loss sample**. TradeGuard calculates charges, shows the fee-adjusted loss, records the breached rule, and starts cooldown.
3. After the 30-second demo cooldown, click **Load trade-count sample** to show the daily trade-count guardrail.
4. After cooldown, reset, then click **Revenge burst ×5** to show the rolling velocity guardrail.
5. Download the audit CSV.

For drawdown, click **Load peak sample**, then add losing round trips until the drawdown guardrail trips.

## Demo fee assumptions

`Data/config.json` uses a configurable NSE equity intraday example: brokerage at 0.03% capped at ₹20 per executed order; STT at 0.025% on sell turnover; NSE transaction charges at 0.00307%; SEBI turnover charges at ₹10/crore; stamp duty at 0.003% on buy turnover; GST at 18% on brokerage, transaction, and SEBI charges. The rate references are [Zerodha's published charge table](https://www.zerodha.com/charges) and [NSE's statutory charge information](https://www.nseindia.com/static/invest/first-time-investor-sebi-turnover-fees-stt-other-levies). These are sample settings; confirm the applicable segment, exchange, broker, rounding, and current rates before any live use.

## Native UiPath status

The requested native XAML workflows are **not present yet**. Local inspection found no UiPath Studio/Robot installation, no cached `UiPath.System.Activities` or `UiPath.UIAutomation.Activities` packages, and no .NET runtime. The UiPath CLI's headless project initializer consequently cannot start its Helm engine. The config and simulator are ready as prototype assets; native project generation, UiPath validation, and Robot dry-run require Studio/Robot and the activity packages to be installed.

## Simulator selectors

The stable DOM IDs for the screen values are in `Data/config.json` under `selectors`. `demo_broker.html` exposes realized and unrealized P&L, buy/sell turnover, completed trade and executed order counts, the timestamp tape, and market status. The browser prototype calculates the estimated fees, net P&L, rolling velocity, drawdown, cooldown, and CSV export for demonstration.
