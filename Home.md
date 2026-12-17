US Check Printing prints US checks and their stubs from ERPNext Payment Entries. You place each field to fit the check paper of your bank, once, in a **US Check Print Template**. After that, every payment prints on that paper.

![The printed check with its stubs](images/printed-check.png)

## What prints

- The date, the payee, the check number, and the amount in figures and in words, such as "One Thousand Two Hundred Thirty-Seven and 05/100".
- Asterisks that fill the empty space around the amount, so no one can add to it.
- The payee's address for a window envelope, a memo line and a signature image, when you turn them on.
- A stub above the check, below it, or both. The stub lists the invoices that the check pays, with the totals.

## Pages

1. [Set Up a Check Template](Set-Up-a-Check-Template): make a template, measure your check paper and create its Print Format.
2. [Template Settings](Template-Settings): every option of the Settings tab.
3. [Print a Check](Print-a-Check): print a payment, and fix a print that is off its mark.

## Requirements

- Frappe v16 and ERPNext v16.
- The **Accounts Manager** or **System Manager** role to make and change templates. The **Accounts User** role can print checks with them.

## Install

```bash
bench get-app https://github.com/UnifyXperts/US-Check-Printing --branch version-16
bench --site <site> install-app us_check_printing
```

The app adds no icon to the desk. Its templates are in the **Setup** section of the **Accounting** sidebar.
