* Run PowerShell as administrator
* Execute next commands:

`Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force`

`npm install --global --production npm-windows-upgrade`

`npm-windows-upgrade --npm-version latest`

`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force`

* Check if warning message gone:
`npm --version`