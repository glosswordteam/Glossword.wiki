# Getting started

This page explains how to create your first dictionary in Glossword and fill it with terms. It assumes that Glossword is already installed and that you know the login and password of the administrator account created during installation.

## Log in to the administrative interface

1. Open `gw_login.php` in your Glossword installation, for example `https://example.com/glossword/gw_login.php`.
2. Enter your login and password.
3. After login you are taken to the administrative interface, `gw_admin.php`.

The main menu of the administrative interface lists the sections you have access to: **Terms**, **Dictionaries**, **Topics**, **Visual themes** and others.

## Who can create a dictionary

To create a dictionary, the user account needs one of the following permissions:

- **Allowed creating and editing own dictionaries**
- **Allowed editing program settings**

The administrator account has these permissions by default. Permissions of other users are set in **Users → Edit**.

## Before you start: topics

Every dictionary belongs to a topic. Topics group dictionaries in the catalog on the main page of the site.

The installer creates one topic, **The list of dictionaries**, so you can create a dictionary right away. To add your own topics, open **Topics → Add**.

## Create a dictionary

Open **Dictionaries → Add**. The form has two groups of fields. Required fields are marked with a red asterisk (**\***).

### General settings

| Field | Description |
|---|---|
| **Published** | When checked, the dictionary is visible to site visitors. Uncheck it to prepare the dictionary in private and publish it later. Checked by default. |
| **Title** \* | The name of the dictionary. It is also used to build the dictionary URI. |
| **Description** | The text for the title page of the dictionary. |
| **Topic** \* | The topic in the catalog the dictionary belongs to. |

### Visual settings

| Field | Description |
|---|---|
| **Default language** \* | The language of the dictionary interface. For a multilingual dictionary, keep **As in the system settings**. |
| **Visual theme** \* | The set of HTML templates used to display the dictionary. Keep **As in the system settings** to use the site-wide theme. |

Click **Save**. Glossword creates the database table for the terms of the dictionary and opens its settings page.

The name of the database table is chosen by Glossword, for example `gw_dict_x2ufh6jr`. You do not need to enter it.

> In Glossword 1.8.14 and earlier, the form also has the **Database table name** field in the **System settings** group, with a generated name. Keep the generated name.

## Configure the dictionary

The settings page (**Dictionaries → Edit**) contains more options than the form for a new dictionary. You can return to it at any time from **Dictionaries → Browse**.

The most useful options for a new dictionary:

- **General settings**
  - **Short description** — the text shown next to the dictionary in the catalog.
  - **Keywords** — keywords for the META tag of the dictionary pages, separated by commas.
  - **Uniform resource identifier (URI)** — the part of the dictionary address. Shown only when pages use URI-based links.
- **Visual settings**
  - **Custom alphabetic order** — the sorting order and the letters of the alphabetic toolbar.
  - **Virtual keyboard** — the on-screen keyboard shown next to the search field.
  - **The number of terms per page** and **The number of terms per page in search results**.
  - **Show alphabetic toolbar (A-Z)**, **Show the full text of definitions instead of preview** and other display options.
- **Dictionary elements settings** — the parts of a definition used in this dictionary: transcription, translation, abbreviation, synonyms, see also, source and others. Enabled elements appear in the term editing form.
- **Settings for internal search engine** — the minimum search string length and stopword filtering.
- **System settings**
  - **Database table name** — shown for reference. Starting with Glossword 1.8.15, it cannot be changed.
  - **Assign this dictionary as main page** — open this dictionary instead of the catalog on the main page of the site.

Click **Save** to apply the changes.

## Add terms

There are two ways to fill the dictionary.

### Add terms one by one

1. Open **Terms → Add**, or click **Add a term** at the top of the dictionary settings page.
2. Select the dictionary if prompted.
3. Fill in the term and its definition, then click **Save**.

### Import terms from a file

1. Open **Terms → Import**.
2. Select the dictionary.
3. Upload a file with terms.

The XML format for import and export is described in [[Dictionary XML Specification]].

## Check the result

Open the main page of the site. A published dictionary appears in the catalog under its topic. If the dictionary is not shown, check that:

- **Published** is checked in the dictionary settings;
- **Created at** in the system settings of the dictionary is not set to a future date: a dictionary appears on the site only after this date;
- the topic of the dictionary is active.



