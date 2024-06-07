## find SKU

```bash
$ az login
$ az vm image list --offer windows-11 --all
[
  {
    "architecture": "x64",
    "offer": "windows-11",
    "publisher": "MicrosoftWindowsDesktop",
    "sku": "win11-21h2-avd",
    "urn": "MicrosoftWindowsDesktop:windows-11:win11-21h2-avd:22000.1100.221015",
    "version": "22000.1100.221015"
  },
  {
    "architecture": "x64",
    "offer": "windows-11",
    "publisher": "MicrosoftWindowsDesktop",
    "sku": "win11-21h2-avd",
    "urn": "MicrosoftWindowsDesktop:windows-11:win11-21h2-avd:22000.2713.231231",
    "version": "22000.2713.231231"
  },
...
```