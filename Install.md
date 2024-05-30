Welcome to the ws-front-end wiki!

There are 3 directories on the EC2 instance

1. ws-backend
2. proxy-server
3. ws-frontend

These are run using pm2 using node & express.

If you navigate to http://fxapi.webstersystems.co.uk/ you can access the FX panel.

To start everything run `pm2 start all` and stop everything run `pm2 stop all`.

The github actions script handles auto-deployment to EC2.


