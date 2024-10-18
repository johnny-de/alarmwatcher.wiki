# Alarmwatcher
* How to install
  * Docker
  * Non-Docker
* How to use
* Set timezone
* Use Darkmode
* FAQ

# How to install
## Docker

    docker run -d --restart=always -p 3777:3777 -v alarmwatcher_data:/app/data --name alarmwatcher johnnyde/uptimekuma:latest

Alarmwatcher is now running on [http://localhost:3777/](http://localhost:3777/).

## Non-Docker
### Requirements

* Platform:
  * Major Linux distros such as Debian and Ubuntu etc.
  * Windows 10 (x64), Windows Server 2012 R2 (x64) or higher
* [Node.js](https://nodejs.org/) - tested for v20.17.0
* [npm](https://www.npmjs.com/) - tested for 10.8.2
* [Git](https://git-scm.com/)
* [pm2](https://pm2.keymetrics.io/)

### Installation
```
git clone https://github.com/johnny-de/alarmwatcher.git
cd alarmwatcher
npm run setup

# Install PM2 if you don't have it:
npm install pm2 -g && pm2 install pm2-logrotate

# Start Server
pm2 start server.js --name alarmwatcher
```
Alarmwatcher is now running on [http://localhost:3777/](http://localhost:3777/).


# How to use
* verweis auf API-docs, aber auch nochmal kurze zusammenfassug geben

# Set timezone

# Use Darkmode

# FAQ


# NOTIZEN
* Uhrzeitformat und Umrechnung erfolgt auf Basis der Einstellungen des Browser. Wenn anders sein soll, dann bitte im Browser umstellen (Link einfügen, wie es bei den größten geht)
* Änhlich mit Darkmode. Ach hier wird die Einstellung des Browsers übernommen.
* 'How to Install' sollte identisch zu uptimekuma sein und kann von dort übernommen werden
