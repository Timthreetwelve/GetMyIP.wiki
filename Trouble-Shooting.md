### To check external (public) IP information:

Open PowerShell in Windows Terminal and enter the following line to check **ip-api.com**

``` PowerShell
Invoke-RestMethod -Uri 'http://ip-api.com/json' | Format-List
```

or

Open PowerShell in Windows Terminal and enter the following line to check **seeip.org**

``` PowerShell
Invoke-RestMethod -Uri 'https://api.seeip.org/geoip' | Format-List
```

If you receive an error, try their websites: [ip-api.com](https://ip-api.com) or [seeip.org](https://api.seeip.org)