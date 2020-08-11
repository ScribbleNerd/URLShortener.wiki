# Deploying Tutorial

1. [Download and install NodeJS](https://nodejs.org/)
2. [Download the cleaned up source code](https://github.com/ScribbleNerd/UrlShortener/releases)
3. Unzip the archive
4. Navigate to the folder in terminal or cmd
5. Execute `npm install`
6. Navigate to `extractedfolder/src/json/` and open `config.json` in a text editor
7. Change the `sitename` to your site's name
8. Follow [this guide](https://github.com/ScribbleNerd/URLShortener/wiki/SSL) to generate and apply ssl certificates
9. Open db.json in a text editor
10. Remove the text `"example":"https://www.example.com","scribblenerd":"https://www.scribblenerd.com"` (don't remove anything else)
11. Go back to the root of the extracted folder.
12. Run `node .` on Windows, and `sudo node .` on Linux and macOS, and enter your password if prompted.
13. Go to `localhost` in a web browser and you should see the front end. If you have any issues deploying, [make an issue](https://github.com/ScribbleNerd/URLShortener/issues)