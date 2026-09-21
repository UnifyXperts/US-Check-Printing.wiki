US Check Printing can be installed on an existing Frappe and ERPNext v16
site using Bench.

## Prerequisites

Before installing US Check Printing, make sure your environment has:

  Requirement   Version
  ------------- ---------------
  Frappe        v16
  ERPNext       v16
  Python        3.14 or later

ERPNext is required because US Check Printing generates Print Formats
for the **Payment Entry** DocType.

## Install Using Bench

Go to your bench directory:

``` bash
cd $PATH_TO_YOUR_BENCH
```

Download US Check Printing from GitHub:

``` bash
bench get-app https://github.com/UnifyXperts/US-Check-Printing.git --branch version-16
```

Install the app on your site:

``` bash
bench --site your-site.com install-app us_check_printing
```

Replace `your-site.com` with the name of your Frappe site.

For example:

``` bash
bench --site erp.example.com install-app us_check_printing
```

## Verify the Installation

After installation, log in to your ERPNext site and search for:

**US Check Print Template**

Open the DocType to verify that the app has been installed successfully.

You can now create a template and configure the layout of your check
stock.

## Updating the App

To update US Check Printing, go to the app directory and pull the latest
changes from the `version-16` branch:

``` bash
cd $PATH_TO_YOUR_BENCH/apps/us_check_printing
git pull origin version-16
```

Return to the bench directory and migrate your site:

``` bash
cd $PATH_TO_YOUR_BENCH
bench --site your-site.com migrate
```

If the update includes frontend assets, rebuild them with:

``` bash
bench build --app us_check_printing
```

Then clear the site cache:

``` bash
bench --site your-site.com clear-cache
```

## Uninstalling

To remove US Check Printing from a site:

``` bash
bench --site your-site.com uninstall-app us_check_printing
```

Uninstalling the app removes the app's DocTypes and related app data
from the site.

Print Formats that were generated from **US Check Print Template**
should be reviewed separately if you no longer need them.

## Next Step

Once the app is installed, continue with [Setting Up a Check
Template](/us-check-printing/setting-up-a-check-template).
