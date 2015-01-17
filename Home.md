Welcome to the harbour-budgetbook wiki!

Installation
------------

Simple build with Sailfish OS SDK; for harbour, please remove qml/QChart/.git before building the RPM.

Database Scheme
---------------

This section contains an informal description of the database scheme by listing all tables and fields. Types are omitted, but the meaning of the fields is described here. Other subsections list changes between scheme versions. Scheme upgrades are automatically performed by the app when loading the database.

### Version 0.1

    categories (id, name)
    tags (id, name)
    shop_types (id, name)
    shops (id, name, type, category)
    invoices (id, at, shop)
    invoice_items (id, invoice, category, remark, price)
    invoice_item_tags (id, invoice_item, tag)

* shops.type is the id of a shop_types row, shops.category is the id of a categories row.
* invoices.at refers to a date. It is stored as ISO8601 string, but the function that creates entries in version 0.2.1 (and below) has a bug, so in fact dates are invalid. This field is upgraded in version 0.2 of the scheme.
* invoices.shop refers to a shops row.
* invoice_items.invoice refers to an invoices row, invoice_items.category to a categories row. remark is an optional field that may be NULL.
* invoice_item_tags.invoice_item refers to an invoice_items row, invoice_item_tags.tag refers to a tags row.

### Version 0.2

    invoice_items (id, invoice, category, remark, price, currency, pri_price)

* The meaning of invoices.at is changed: It is stored in UNIX time, i.e. seconds since 1970-01-01 00:00:00.
* The invoice_items table is changed in order to provide support for multiple currencies. (price, currency) refers to the price as entered by the user. pri_price refers to the price in the user's primary currency. Upgrade strategy: currency is set to *primary_currency* from settings, pri_price is set to price.
