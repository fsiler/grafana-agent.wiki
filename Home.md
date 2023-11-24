Welcome to the grafana-agent wiki!

## Build
```bash
make agent
```

## Code setup
```powershell
if ((Get-Command "choco" -ErrorAction SilentlyContinue) -eq $null) {
  $InstallDir="$env:userprofile\build\choco"
  mkdir -force -ErrorAction SilentlyContinue (split-path $InstallDir)
  $env:ChocolateyInstall="$InstallDir"
  [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
  iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
  choco feature enable -n allowGlobalConfirmation
}

choco feature enable -n allowGlobalConfirmation
choco feature enable -n useFipsCompliantChecksums
choco feature enable -n useRememberedArgumentsForUpgrades
choco upgrade all
choco install git vscode make mingw yarn golang
```