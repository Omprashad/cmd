# cmd

setup

powershell -NoProfile -ExecutionPolicy Bypass -Command "$u='https://raw.githubusercontent.com/Omprashad/cmd/main/akiko_inv_manage.cmd'; $f='C:\Windows\Temp\akiko_inv_manage.cmd'; Invoke-WebRequest -Uri $u -OutFile $f -UseBasicParsing; Start-Process -FilePath $f -Verb RunAs"

cleanup

powershell -NoProfile -ExecutionPolicy Bypass -Command "$u='https://raw.githubusercontent.com/Omprashad/cmd/main/cleanup.cmd'; $f='C:\Windows\Temp\akiko_inv_manage.cmd'; Invoke-WebRequest -Uri $u -OutFile $f -UseBasicParsing; Start-Process -FilePath $f -Verb RunAs"
