Welcome to the Campus-of-Vaasa-room-locator wiki!


Technical documentation will be inserted here

# Node.js and npm for frontend development (for linux, windows instructions coming soon)

## Install node.js
1. Download node.js tar from https://nodejs.org/en/ (currently 6.9.1 LTS)
2. Go to folder where you downloaded the tar package
3. Run command `sudo tar -xJf "NAME-OF-THE-TAR-PACKAGE" -C /usr/local --strip-components=1`
It will extract node.js to /usr/local correctly.
4. Make sure that node was installed correctly with command `node -v`. It should echo the version (v.6.9.1)

## Install npm (node package manager)
1. Read more about npm if you're interested: https://docs.npmjs.com/getting-started/what-is-npm <- it is powerful tool used to share code between frontend developers
2. Run command `sudo npm install npm@latest -g`
3. Verify successful installation with `npm -v`

## Run frontend against backend
1. Make backend running with following commands:
`make start-local-db` and
`make app`. If you have local db already running, run `make stop-local-db` first. Currently the building isn't so smooth so you have to wait appr. 10 seconds between `make start-local-db` and `make app`.

2. When the java backend application is running, open second terminal and go to HTML directory and run commands:
`npm install` and
`npm run dev-server`. The first command is only needed at the first time; it loads needed dependencies to node_modules folder.

3. Development server starts at http://localhost:8082. It hosts contents of HTML folder on server and proxies all api requests to the actual backend server. So when changes are made, only refresh of the page is needed and new changes can be tested.