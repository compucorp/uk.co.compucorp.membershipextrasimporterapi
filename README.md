[![Tests](https://github.com/compucorp/uk.co.compucorp.membershipextrasimporterapi/actions/workflows/tests.yml/badge.svg)](https://github.com/compucorp/uk.co.compucorp.membershipextrasimporterapi/actions/workflows/tests.yml)

# Membershipextras Importer API

This extension provides API endpoints for importing data via the [CSV Importer](https://github.com/eileenmcnaughton/nz.co.fuzion.csvimport) extension, using the data model from the [Membershipextras](https://github.com/compucorp/uk.co.compucorp.membershipextras) suite.

## API Endpoints

### MembershipextrasImporter
Imports Payment Plan membership orders and direct debit information.

More details about the functionality and fields mapping are available here (not publicly available document yet):
https://compucorp.atlassian.net/wiki/spaces/ME/pages/2307489795/Membership+importer+Ready+for+kickoff+Payment+plan+importer

### RecurringDonationImporter
Imports recurring donations with GoCardless integration. For each CSV row, the importer:

1. Validates the GoCardless mandate
2. Resolves or creates a contact (by ID, external ID, email, or first+last+email)
3. Creates a recurring contribution (status: In Progress)
4. Creates a first pending contribution with line items
5. Creates a GoCardless subscription

## Requirements
CiviCRM 5.51 or later. The automated tests run on CiviCRM 6.4.1 with PHP 8.3 and PHPUnit 9.

## Dependencies
To be able to use this extension you will need :

- [Membershipextras extension](https://github.com/compucorp/uk.co.compucorp.membershipextras) : Which provides support for payment plan memberships.
- [CSV Importer extension](https://github.com/eileenmcnaughton/nz.co.fuzion.csvimport) : Which provides the mechanism to import CSV files using any API Endpoint.
- [GoCardless extension](https://github.com/compucorp/io.compuco.gocardless) : Required for the RecurringDonationImporter endpoint.
- [Automated Direct Debit extension](https://github.com/compucorp/io.compuco.automateddirectdebit) : Required for the RecurringDonationImporter endpoint.

And optionally :
- [Manual Direct debit extension](https://github.com/compucorp/uk.co.compucorp.manualdirectdebit) : In case you have payment plan orders paid with Direct debit.

## Usage

This extension is to be used within [CSV Importer](https://github.com/eileenmcnaughton/nz.co.fuzion.csvimport) extension, by going
to the extension import screen and selecting `MembershipextrasImporter` or `RecurringDonationImporter` in "Entity To Import" select list:

![1](https://user-images.githubusercontent.com/6275540/115318172-e0d96d00-a185-11eb-9350-704a0f2370c6.png)

Then choose the CSV file you want to import and go through the rest of the steps. Though, hence the following:

1- Once the import begins, it will process rows in batches and it will trigger separate Ajax request for each batch, the number of rows to be processed
in each batch are controlled by "Number Of Items To Process For Each Queue Item" setting :

![2](https://user-images.githubusercontent.com/6275540/115318178-e3d45d80-a185-11eb-909e-5e8a425dbdd8.png)

You need to choose a number that is not very large which might result in timeout issues, nor a number that is very small that result in a lot of Ajax
requests to the server. For example, suppose you have 100,000 records to import and suppose that your PHP timeout setting is 60 seconds, if you select
the number of items to process setting to be 1, then the importer will trigger 100,000 ajax request to the server which is a lot, and if you choose a number
such as 10,000, then the importer will most likely take more than 60 seconds to process such number of rows in a single Ajax request, so try to find a number
that works best for your server configurations.

2- Both "Allow Updating An Entity Using Unique Fields" and "Ignore Case For Field Option Values" do not work currently, and enabling them will prevent the importer
from running and might cause issues. So just keep them disabled. Although hence that `MembershipextrasImporter` API will by default try
to update existing records, also hence that it by default looks for existing records using the supplied external id for each entity.

![3](https://user-images.githubusercontent.com/6275540/115318186-eb940200-a185-11eb-89a3-8766f4125e70.png)

3- Depending on your server configurations and the size of the data you are trying to import,you might need to consider increasing
the following configurations:

A- Nginx `client_max_body_size`.
B- PHP `upload_max_filesize` and `post_max_size`.
C- CiviCRM `Maximum File Size` which is available at `/civicrm/admin/setting/misc?reset=1` and should match PHP `upload_max_filesize`.

also consider splitting large files into smaller ones and import them one by one.

## Running the tests
The PHPUnit tests are headless tests that run against an installed CiviCRM site with `cv` available and a separate test database set in `civicrm.settings.php` (`$GLOBALS['_CV']['TEST_DB_DSN']`). Membershipextras, Manual Direct Debit, Automated Direct Debit, Finance Extras, GoCardless and CSV Importer must be in the extensions directory. From the extension directory:

```bash
phpunit9
```

The GitHub Actions workflow in `.github/workflows/tests.yml` builds such a site (CiviCRM 6.4.1 on the `compucorp/php-fpm.civicrm:8.3` image, MySQL 8.0) and runs the suite on every pull request.
