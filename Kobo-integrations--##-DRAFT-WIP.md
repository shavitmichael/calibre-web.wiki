## Setup
Kobo integration must first be enabled in CalibreWeb by toggling on the **Enable Kobo sync** checkbox in the **Basic configuration >> Feature Configuration** page.

The **Kobo eReader.conf** file found under the **.kobo** directory on Kobo devices is used to configure which URL the device uses for syncing books. By default, the config file contains the following row:

``api_endpoint=https://storeapi.kobo.com `` 

Users can generate a URL to sync with CalibreWeb instead by cliking the **Create/View** button under their CalibreWeb profile page.

## Feature support:
### Book management
Adding books to Calibre/CalibreWeb will cause them to appear on the device the next time it Syncs with CalibreWeb.

Deleting a book from Calibre/CalibreWeb **will not** cause it to be removed from the device on the next Sync. In order to trigger deletions from their devices, users must archive books and then sync their devices.

### Reading state and statistics
Book progress and reading statistics are synced with and stored in CalibreWeb. At the moment, CalibreWeb will only display whether books have been completed (Read) or not (Unread).

### Store purchases
