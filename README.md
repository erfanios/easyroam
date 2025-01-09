# easyroam

Please follow the steps below to setup eduroam wifi on devices using Ubuntu/Linux. We presume that you are using the NetworkManager.

You will need a connection to the internet (e.g. ethernet cable or mobile) to setup easyroam.

## Create and download configuration profile

First log in at https://easyroam.de.

After logging in, select **Manual options**. Select the option **PKCS12** and enter a name for the profile.

You will then receive a PKCS12 file for download.

## Install the profile

Download the easyroam-Installer skript from this repository. Then create your eduroam configuration using the previously downloaded PKCS12 file (if you are using the NetworkManager):

```bash
bash configure-eduroam-with-easyroam "YOUR-PKCS12-File"
```

Now the eduroam wifi should connect automatically.
