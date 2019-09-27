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

-----BEGIN CERTIFICATE-----
MIIE4jCCAs2gAwIBAgIJAIhobjlyU1U/MA0GCSqGSIb3DQEBCwUAMCAxHjAcBgNV
BAMMFTM1LjE5NS4yMTEuMTg4LnhpcC5pbzAeFw0xOTA5MjcxMzQzNThaFw0xOTEw
MjcxMzQzNThaMCAxHjAcBgNVBAMMFTM1LjE5NS4yMTEuMTg4LnhpcC5pbzCCAh4w
DQYJKoZIhvcNAQEBBQADggILADCCAgYCggH9GU2yh6Q2tNLXrMvstzxUWORJ0VsC
dAuIfcBmYKkXZ0LKdGcwg0NVhl4bxp5qCNT01iVth4gmL9ouPR8RVb5JRaiWNi8D
70zQ8AJu66ZcbeWzdfSIMESlJRDFD9ljg1N0MVb6xO/F245Gq+ssMu+8ssb0MXNR
gV6KtZqpcCzQwqRPf/fY+M3Zu4e+U6xDG/yXk3FyIeWAHqYWqZOdTwTmVT6ibMdZ
tqHmg2u+j+xikCJoQdc43+yxCWj3i38+vGyE2jLVVYTB9OQ8PJ2qtXm5L7QEpE8S
/MWSt8N9V+MRnZZ3VxzIo4m28SMOJ5Qn+S0Ves2dZ9mE2AQuCXAAgzWjWGk0JIjq
Ueo+UO2A61WAAmPnAhz34ONTH7+lqHKVLLshcU2ctht0XSwtYaovPMiQACsPCwiH
ivOcq7PgZ6455+nbh1h9NMY2GfYxbyRvT1niGmK6h67SUrQBkOszbPxz1QliIGBx
oqCQMJ/8Lz6tzHkFD0ac2iiPgtB5GqBlxC+ZC/7JfAeHoFi1EaYrIayht1wl9K96
ns1GfMIwupKPEdO9uvcKhDG8R+tqTZVA0xOk9f0SevJ3OawDhPAXOe72sx9OTMeL
LykEu0IgqpNMg5od6krYeP5IHMfgJ/sZkn6lQy4pfTQQn1ptR2kuI/VKpRysncmg
dLISoGdEMa0CAwEAAaMmMCQwIgYDVR0RBBswGYIXKi4zNS4xOTUuMjExLjE4OC54
aXAuaW8wDQYJKoZIhvcNAQELBQADggH+AA7R0HelsEnf2whf+oNHpcCUnmICjPLY
y0HiyNkAQKhpebltnyV/KGaem8K8tbkub0k908aKeuaLxdIpXyctGPfjYj5GLcCr
m2UPBg/Be77m0XpbpmakaMMptfZSmNPahj9413MR4xnDILQ0vj028UwrO0Cx0xD/
4kSK+gf2EFeVD1STBByYcIq+r8LBVT3l0u0AbF7hhzKIUY2y+GhAsm7HuIoV84HE
ghJI+HiEY6Bdcdz3YJjVxN55KoLwPR9/UGHINUv809CajayxezGGCdpRKn0QV/7A
s6zpFDWNlS8tgvxJrp+dQNbc3WoTe8usvS7MTNG2iNwe1C+mHGqzCBP1MLeCAiO+
Kauta8eOiC+lmP/tpEbf2wx/MOjj6e4Pegvwn2OOOr1PvdPg/r8eDhx3QWNblk+S
b8tr0ViM24vTs26zM2X8vN04HfquJ+tPSWrUTFHw4mQLirfxTPeCZK1mQELz+71Y
G18weptilASkBzGO2IENnVFudydNbBSCRnWNLQf9WxuqO4/Yx4LAYc0enb8hSyCk
vE+t4C6Lz0aigq+Zr09mXyoMouiKBenkpuqUvYuNjyyJQsxEHGeNpsIjupD9bVH3
yE7fr9EEAQSenGIf0SwXgHr0j+BB3TyzGrQc+rj+Xl8T7y2AEgGsSJBY9A4EfE7j
2Ovww/wr
-----END CERTIFICATE-----