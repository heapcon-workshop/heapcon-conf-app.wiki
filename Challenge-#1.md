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

`-----BEGIN CERTIFICATE-----
MIIE4jCCAs2gAwIBAgIJALDd8MksrehyMA0GCSqGSIb3DQEBCwUAMCAxHjAcBgNV
BAMMFTM1LjE4OS4yMTQuMTcxLnhpcC5pbzAeFw0xOTA5MTgxMzUyNThaFw0xOTEw
MTgxMzUyNThaMCAxHjAcBgNVBAMMFTM1LjE4OS4yMTQuMTcxLnhpcC5pbzCCAh4w
DQYJKoZIhvcNAQEBBQADggILADCCAgYCggH9FkmMh9kth20Rp54bK86P74T0SZd8
ScvMJiJ2FxuDP0xy34UmT1MiU5BVFnoR4iGgYGHL3RDPYWZ8/cwDX/ymKZFGanOX
6yOgzxdBv6Mh1XAfREaaLZlqVKkXI1PREmbbQQyEweZE9YNU551wV7eRwBeQyUnb
hKn6HxH/C/K8PuSitpnTmjZ7OqZYCBbhu2VXkv2Cq5XmsAH679zMDYtb0QGc3edR
1GLhYsyNq02ekRWgMHEKZ7dFFEvt8VQ0hPIEIedyIUKY+SOBc0mvQfx2ID9M0OHO
oNQgOjFzln1F3QKBnhX0Bp9MUs1CACdzbTXDorDvHuLSbG5XbCeeTODh2Ikqo3XO
mqpqTcrdYFb+Weu9ZOnbkF4KHSflS9Lka/8BPr7kZnvzibYbcF7m1aVEIUo5xwv+
shY0B2JPC85Ypkq9TwJOKLZtXii8ClL4m/5RcaK1kwEmEORH3ZUo62Nq2/XocsVY
GgVsInaWqDTCU7HyjZy/behmsyxmABSIHctZGDDep+vEng4/symh34G3jwwpGzBV
GEsJKWyEc/rpFZflwThJcrFk1j2QBBiuFV3s+ckUJERAUFxyJkTLhnukzKzpXIC2
UxyTplumX90nR4gORT2ArdX3s85qyMqM0Y5NJs616x13124jIXS5GBS59LegLWcH
lGERSCnEhVUCAwEAAaMmMCQwIgYDVR0RBBswGYIXKi4zNS4xODkuMjE0LjE3MS54
aXAuaW8wDQYJKoZIhvcNAQELBQADggH+AAv30RLYUtq+++kt4Ab/akHPH6WWlMBE
bT7W8O2+laKD7+jnWNAaYxH1SSqazCgKB/F0wby4/WgR4Mz6kCUYkgQJWPFdhKDS
OkJnyivaR9vuaVUxJpBNDf9q4syYZtmULlPSvsBAtIyNXcSgYfC1+mhXkUFcPuPH
KC+gGqqokyy/4GKWr6Z9Rw2xH/wps+Rgsn8Tlix1J1Nu3lVyfcCz5MGbTXB49+RZ
wtNieaiJqyByKWUdXQm54HMp02Ft7WAV1ZZKzIOYgPUDqV3l6RE3g79ANmJm5ou3
4dXwTYhjUaww95V65+f/yKcU9Q/Y0b6DusUy//XiNq8wzpjQBHzkAAUI7oPrdbtR
TJR/9B73gz+Q4lCcroOD7aHlra+3ZeoVzO6hvzUrPLC0gFxmY1lke1/7fptbrojP
qORrGT6L2BBf77PRz8pfkJcIG+1OibGrwo7iT8zOhzFn5SaX80vy/jjzHCvhHkfP
rxZEYUYc/vpau6AXfFoVMpAQSXHFBI3aB9/V5Z54uvihWv5U8FK+4CW9OU/mRl9w
UpFUn/byXunwKzLXKpSh9tYRHaEHP4YLZUaCmLXk9HbzUmcWeDdkThBv5cC2g39O
1YbR+mJ5CRvChsoIyWhKcs4V10j3loLD4l9X7Uw5+dMKcSYHM3aILCqEqgePbJQR
oGnC2mMh
-----END CERTIFICATE-----`