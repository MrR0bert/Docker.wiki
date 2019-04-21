While attempting to start using Traefik, after running "docker-compose up" Docker seems to have a hard time with networks. It keeps giving the error 'driver failed programming external connectivity on endpoint'.

The only solution I can find online is restarting Docker?

First I tried restarting the service with PowerShell:

`PS >Get-Service *docker* | Restart-Service -Force`

This however breaks Docker...

Then I closed Docker for Windows by quitting it through the systray icon and starting it from the start menu. This seemed to do the trick!