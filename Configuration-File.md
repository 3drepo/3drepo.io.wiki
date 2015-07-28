Configuration descriptions
--------------------------

For an example please see the config/config_sample.js file in the repository.

**apiServer**: settings for the server to run with
* **host_dir**: set a directory for the API server to run on
* **hostname**: hostname on which api server is running
* **http_port**: port to run the API http service on
* **https_port**: port to run the API https service on
* **external_port**: set to the external port that the API broadcasts on (set to http_port or https_port)
* **protocol**: **(Optional)** Override the protocol of the URL for inlined requests to the API server. 
If left out defaults to the protocol of the requesting service.

**googleApikey**: key for accessing various Google APIs (optional)

**cookieSecret** : Secret passphrase for cookies, can be anthing.

**cookieParserSecret** : Another secret passphrase, can be anything.

**vhost**: true/false - Set to true when the services should run under separate VHOST (if all ports are the same but the hostname as different, also includes an API server that runs under a directory). Set to false if you are running under different ports.

**defaultFormat**: If no extension is specified to the REST API then we assume this format as default.

**servers**: array of configurations for different front end services that use the rest api. These are under different subdomains or different hostnames.
* **hostname**: hostname under which the service runs
* **http_port**: http port on which the service would run
* **https_port**: https port on which the service would run
* **template**: JADE template file to use for the service

**logfile**: settings for logging
*  **filname**: output name of the log file
*  **console_level**: logging level to output to the console
*  **file_level**: logging level to output to the log file
*  **js_debug_level**: determine to use the full js, or the minified version (debug = full, otherwise minified)

**db**: settings to connect to the mongo database
*  **host**: host on which the mongodb runs
*  **port**: port on which to connect to the mongodb
*  **username**: username to use for mongodb authentication
*  **password**: password to use for mongodb authentication

**ssl**: **(Optional)** settings for ssl encryption, leave this out to disable it.
*  **key**: filename of ssl encryption key
*  **cert**: filename of ssl encryption certificate
*  **ca**: filename of certificate authority certificate (optional)

