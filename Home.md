## Developing
This plugin needs to work with poi server. Steps:

1. Make sure you're using dev mode of poi so that the `SERVER_HOSTNAME` is pointed to `127.0.0.1`
1. Install mongodb
1. Start mongodb, assuming `~/tmp/mongodb` is the database file path:
    ```shell
    mongod --dbpath ~/tmp/mongodb
    ```
1. Clone poi server repo, install npm dependencies, and launch server. Using process manager like `PM2` could be better
    ```shell
    pm2 start --name 'poi-server' index.js --watch
    ```

Now the poi server is ready for data transfer, and your reports will go into the database you started.

## Building new reporters
The existing reporters are good example to start with.

You will need to add handler on server side