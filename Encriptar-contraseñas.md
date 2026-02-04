Para enviar una contraseña encriptada por mail
https://password.link/en

Para generar alguna contraseña random
Windows Powershell

1..20 | ForEach-Object {
  -join ((48..57)+(65..90)+(97..122) | Get-Random -Count 12 | % {[char]$_})
}