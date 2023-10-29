### To check external (public) IP information:

Open PowerShell in Windows Terminal and enter the following line to check **ip-api.com**

``` PowerShell
Invoke-RestMethod -Uri 'http://ip-api.com/json' | Format-List
```

or

Open PowerShell in Windows Terminal and enter the following line to check **ipext.org**

``` PowerShell
Invoke-RestMethod -Uri 'https://api.ipext.org/json' | Format-List
```

If you receive and error, try their websites: [ip-api.com](https://ip-api.com) or [ipext.org](https://ipext.org)