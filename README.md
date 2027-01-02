# Khata

A simple monthly money tracker for salaried people in India. Enter your salary, banks and monthly bills once. After that, tick things off as they happen and the page does the adding.

**Open the app: https://himanshu-joshi07.github.io/khata/**

There is nothing to install and no account to create.

## What it does

- **Monthly list:** salary, rent, EMIs, SIPs and other bills, ready to tick each month.
- **Bank balances:** shows what is in each bank now and what will be left at month end.
- **Low balance warning:** tells you if a bank will run short, on which day and because of which payment.
- **Spending limits:** set a limit for things like food or petrol and see how much is left.
- **Credit cards:** add what you spend on each card, see the total bill next to the bank that pays it, and get a warning near your own monthly limit or when the bank can't cover the bills.
- **Skip or remove:** skip a bill or your SIPs for one month, bring them back, or delete them from a month onwards.
- **Goals:** track an emergency fund, investments, a trip or a debt you want to clear.
- **Quick entry:** pick from a list of Indian banks and common bill names, or type your own.
- **Easy changes:** edit your salary for one month only, or for every month after.

## Your data stays with you

- Everything is saved in your own browser. The app has no server, no login and no tracking.
- People using the same link cannot see each other's data.
- Each browser and device keeps its own data. They do not sync.
- Clearing your browser data deletes your khata, so download a backup every month.

## How to start

1. Open the [app](https://himanshu-joshi07.github.io/khata/) in the browser you use every day.
2. Fill in your salary, banks, monthly bills and goals.
3. Press **Start my khata**.
4. Tick each item when it is paid or received, and add other expenses as you spend.

To keep it on your phone's home screen:

- **iPhone:** open it in Safari, then Share → Add to Home Screen. The icon keeps its data separate from Safari, so always use the icon.
- **Android:** open it in Chrome, then ⋮ → Add to Home screen.

## Backup and moving to another device

1. Go to **Backup → Download backup**. This saves one `.json` file with all your months.
2. Open the app on the other device and choose **Load a backup**.

A backup file holds your salary and balances, so keep it private and never upload it to a public place.

## For developers

The whole app is one file, `index.html`, written in plain HTML, CSS and JavaScript. It has no build step and no packages.

```bash
git clone https://github.com/Himanshu-joshi07/khata.git
cd khata
python3 -m http.server 8000
```

Then open http://localhost:8000.

If you change the code:

- Data is saved in `localStorage` under `khata.v1`, with daily copies under `khata.copies`. Keep these names and the backup format the same so that nobody loses data.
- `clean()` checks every backup that is loaded. Add any new field there, with a default for older files.
- A credit card is an entry in `banks` with `card: true`. What is owed is its balance below zero, and paying the bill is a `move` from a bank to the card.
- Balances are worked out by `run()` from the opening amounts and ticked entries. They are not stored separately.

## Credits

Typeface: [Anek Latin](https://github.com/EkType/Anek) by Ek Type, under the SIL Open Font License 1.1.
