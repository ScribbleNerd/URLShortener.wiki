# Create and apply SSL certificates

1. Follow the [deploying guide](https://github.com/ScribbleNerd/URLShortener/wiki/Deploying)
2. Navigate to `extractedfolder/src/https` in terminal or cmd
3. Remove the current server.key and server.cert files
3. Enter the following command into your prompt: `openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 -k
eyout server.key -out server.cert`
4. Start the server.