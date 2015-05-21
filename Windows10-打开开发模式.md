使用注册表方式：建立一个注册表DWORD为1键值:
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock\AllowAllTrustedApps

建立一个注册表DWORD为1键值:
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock\AllowDevelopmentWithoutDevLicense

使用PowerShell方式：
用管理员身份运行 PowerShell ，输入以下两条命令即可：
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock" /t REG_DWORD /f /v "AllowDevelopmentWithoutDevLicense" /d "1"

reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock" /t REG_DWORD /f /v "AllowAllTrustedApps" /d "1"

在PowerShell（管理员身份运行）输入 Get-WindowsDeveloperLicense 可以检查是否开启。如果没有重启一下电脑再检查即可。