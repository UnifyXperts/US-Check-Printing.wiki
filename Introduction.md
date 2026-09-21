A simple way to print checks from ERPNext **Payment Entry** onto pre-printed check stock.

US Check Printing lets you configure the exact position of the date, payee, amount, and other payment information on a check. Once configured, the app creates a Print Format for **Payment Entry** that can be used whenever a check needs to be printed.

## Why US Check Printing?

Pre-printed check layouts are not always the same. The position of the payee, date, amount, and check stubs can vary depending on the check stock being used.

US Check Printing lets you create separate templates for these layouts without manually building a Frappe Print Format.

With a **US Check Print Template**, you can:

- Set the physical size of the check.
- Position each printable field using measurements.
- Configure checks printed on Regular, Letter, or A4 paper.
- Preview the configured layout while setting it up.
- Generate a Payment Entry Print Format from the template.
- Update the generated Print Format whenever the template changes.
- Create multiple templates for different check layouts.

## How it works

The setup consists of three simple steps:

1. Create a **US Check Print Template** and enter the dimensions of your check layout.
2. Adjust the position of the fields using the live preview, then create the Print Format.
3. Open a **Payment Entry**, select the generated Print Format, and print onto your pre-printed check stock.

The app prints only the variable information from the Payment Entry. Your blank pre-printed check remains responsible for the check design, bank information, MICR line, and any other information already present on the stock.

## Getting Started

Start with [Installation](/us-check-printing/installation) if the app is not installed yet.

Once installed, continue with [Setting Up a Check Template](/us-check-printing/setting-up-a-check-template).

## Guides

- [Installation](https://github.com/UnifyXperts/US-Check-Printing/wiki/Installation)
- [Setting Up a Check Template](/us-check-printing/setting-up-a-check-template)
- [Printing Checks](/us-check-printing/printing-checks)
- [How Check Positioning Works](/us-check-printing/how-check-positioning-works)
- [Troubleshooting](/us-check-printing/troubleshooting)