The **Settings** tab of a template holds every option that is not a position on the Layout tab. Each option starts at the value that prints a plain check. Save the template to update its Print Format.

![The Settings tab of a template](images/template-settings.png)

## Alignment

| Setting | What it does |
| --- | --- |
| Unit | Centimeters or Inches, for every distance on the template. A change converts the distances. |
| Horizontal Offset | Moves the whole print to the right. A negative value moves it to the left. |
| Vertical Offset | Moves the whole print down. A negative value moves it up. |

Use the offsets when your printer prints everything off its mark by the same amount. They move every field and both stubs at once, so you do not have to change each position.

## Text

| Setting | What it does |
| --- | --- |
| Font | Arial, Courier New, Helvetica, Times New Roman or Verdana. Empty uses the font of the print settings. |
| Font Size (pt) | The size of the check text. 0 uses the size of the print settings. |
| Date Format | System Format, MM/DD/YYYY, or Month D, YYYY. |

## Amount

| Setting | What it does |
| --- | --- |
| Amount in Words Format | **Dollars and xx/100** writes the amount as a US check does: "One Thousand Two Hundred Thirty-Seven and 05/100". **System Format** uses the words of ERPNext. |
| Show Currency Symbol | Prints the $ sign before the amount in figures. Clear it when the check paper prints the sign. |
| Fill Empty Space with Asterisks | Prints asterisks before the amount in figures and after the amount in words, so no one can add to the amount. |

## Payee Address

Turn on **Print Payee Address** to print the payee's address under the name, for a window envelope. Set its **Distance from Top Edge** and **Distance from Left Edge** to match the envelope's window.

The address is the payee's primary address in ERPNext. If its country is not the country of your company, the country prints too.

## Memo

Turn on **Print Memo** to print a memo line. **Memo Text** chooses what it holds:

- **Supplier Invoice Numbers**: the supplier's own numbers of the invoices that the check pays, so the supplier can match the payment.
- **Remarks**: the remarks of the Payment Entry.

Set its position and its **Width**. A longer memo is cut at the width, and ends with "...".

## Signature

Attach a **Signature** image to print it on each check, and set its position and **Width**.

The image must be a private file. Only users who can read the template see it, and a PDF shows it only to them. If you attach a public file, the template shows "Signature Not Private". Remove the image, and attach it again with **Is Private** checked.

## Stub

| Setting | What it does |
| --- | --- |
| Print Stubs | Above and Below, Above, Below, or None. |
| Reference Column | **Document Name** prints the ERPNext invoice number. **Supplier Invoice No** prints the supplier's own number. |
| Show Invoice Total in Amount Column | Prints the invoice's grand total in the Amount column. If it is off, the column shows the amount that this check pays. |

The stub lists each invoice or order that the check pays, with its date, and the totals of the check.
