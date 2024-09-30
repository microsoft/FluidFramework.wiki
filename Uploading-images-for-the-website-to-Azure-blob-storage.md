1. Go to https://portal.azure.com.
1. Go to the fluidframework storage account.
1. Click "Storage browser" in the left-nav.
1. Expand "Blob containers," and open the static container.
1. Change "Authentication Method" to "Microsoft Entra user account"
1. Navigate to wherever you want the file to go. Typically this is static/images.
1. Upload the file.
1. Select it and click "Copy URL" in the toolbar to get the URL. It should be of the form: https://fluidframework.blob.core.windows.net/static/images/IMAGE.png
1. Use the same pathname, but replace the hostname of the URL with `storage.fluidframework.com` to get the form:
https://storage.fluidframework.com/static/images/IMAGE.png

> Using storage.fluidframework.com ensures the image is served from our CDN rather than directly from blob storage.