# Z-Library for Dalibre

A book-source plugin scaffold for [Dalibre](https://github.com/djyde/dalibre). The current search code uses `api.example.com` as a placeholder. Z-Library search and downloads require a provider integration first.

## Load the plugin in Dalibre

1. Clone this repository.

   ```sh
   git clone https://github.com/dianliyang/dalibre-plugin-zlibrary.git
   ```

2. In Dalibre, open **Plugins → Add plugin → From a folder…** and select the `dalibre-plugin-zlibrary` folder containing `plugin.json`.
3. Select **Z-Library** in **Plugins**. The plugin declares a masked **API key** setting. Once the provider is connected, enter its key there and click **Save settings**. Keep the field blank while the placeholder endpoint is in use.

## Configure a provider

1. Set the API base URL in `main.js` and list the provider's hosts in `permissions.hosts` in `plugin.json`. Dalibre uses this list for requests, covers, downloads, and redirects.
2. Adapt the exported `search` function in `main.js` to the provider's authentication, search endpoint, and response format. The starter reads the key from `dalibre.settings.apiKey`. Store real credentials in Dalibre’s settings.
3. Validate the plugin from the repository folder.

   ```sh
   npx dalibre-plugin@latest check .
   ```

4. After Dalibre reloads the folder, review the host permissions. Then open **Get books**, choose **Z-Library**, and run a test search.

For details on the manifest, settings, and book-source API, see the [Dalibre plugin guide](https://dalibre.randynamic.org/docs/plugins/).
