## Accessing the GUI

In order to access Kyma GUI you need to import self-signed certificates

### Linux (Ubuntu)
1. Install libnss3-tools

     `sudo apt-get install libnss3-tools`

2. Copy certificate string below to some file on your local (ex. heapcon.crt)

3. Add it to trusted certificates

     `certutil -d sql:$HOME/.pki/nssdb -A -t "P,," -n YOUR_FILE -i YOUR_FILE`

4. Check if it can be found in the list of certificates

     `certutil -d sql:$HOME/.pki/nssdb -L`

**Note**: It may happen that you will need to open browser console and to do a `Empty Cache and Hard Reload` by pressing and holding of page reload button. Additionally, it may happen that access is still not working, so you can just open Network tab in browser console, reload page and open requests that are failing in a new tab so you "force" them to use self-signed certificate next time they are triggered. Happiness of using Linux :)

### MacOS
Paste this command in the command line, copy the certificate string below, and run the command:

`tmpfile=$(mktemp /tmp/temp-cert.XXXXXX) \
    && pbpaste > $tmpfile \
    && sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain $tmpfile \
    && rm $tmpfile`

### Windows
Paste this command in the command line, copy the certificate string below, and run the command as an Administrator:

`powershell "$(Get-Clipboard | Out-File -FilePath kyma.cer | Out-Host;$?) -and $(certutil -f -addstore Root kyma.cer | Out-Host;$?) -and $(Remove-Item -path kyma.cer | Out-Host;$?)"`

### Certificate

`{TO_BE_PROVIDED}`