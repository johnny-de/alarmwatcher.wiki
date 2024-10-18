# How to Install
AlarmWatcher can be installed either using Docker for a quick and easy setup or manually using the non-Docker method. Follow the instructions below based on your preferred installation approach.

## Docker Installation

Docker is the fastest way to get AlarmWatcher up and running with minimal configuration.

> [!NOTE]  
> AlarmWatcher supports only x64 systems. 32-bit systems are not compatible with the Docker setup.

To install via Docker, simply run the following command:

    docker run -d --restart=always -p 3777:3777 -v alarmwatcher_data:/usr/src/app --name alarmwatcher johnnyde/alarmwatcher:latest

Once the container is up and running, you can access AlarmWatcher by navigating to [http://localhost:3777/](http://localhost:3777/).

## Non-Docker Installation
If you prefer a manual setup, you can install AlarmWatcher without Docker by following the steps below.

### Requirements

> [!NOTE]  
> AlarmWatcher only supports x64 systems. Please ensure that your system meets this requirement, as 32-bit systems are not supported.

Before installing, make sure your system meets the following requirements:

* **Platform**:
  * x64-based systems running major Linux distributions such as Debian, Ubuntu, etc.
  * Windows 10 or Windows Server 2012 R2 or higher
* [Node.js](https://nodejs.org/) - tested with version 20.17.0
* [npm](https://www.npmjs.com/) - tested with version 10.8.2
* [Git](https://git-scm.com/) for version control
* [pm2](https://pm2.keymetrics.io/) for process management

### Installation

To install AlarmWatcher manually, execute the following commands in your terminal:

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
* Uhrzeitformat und Umrechnung erfolgt auf Basis der Einstellungen des Browser. Wenn anders sein soll, dann bitte im Browser umstellen (Link einfügen, wie es bei den größten geht)

# Use Darkmode
* Änhlich mit Darkmode. Ach hier wird die Einstellung des Browsers übernommen.
