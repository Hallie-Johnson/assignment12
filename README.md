Rest/GraphQL APIs + React Components Generator: https://github.com/wrannaman/generators 

**API Generation Steps**
1. I ran `install npm i -g sugar-generate` to download the module.
2. Then I created a `monkey.json` file to create a schema that contains the same json schema in the Rest/GraphQL APIs + React Components Generator README.
3. I ran `sugar-generate -t api -f graphql -s monkey.json -o ./my-monkeys` to generate my api and app.
4. I began to start my API by going into the api folder `cd ./my-monkeys/api` and running `npm i` and `npm run start`.
5. I ran into an error with MongoDB not running when running `npm run start`, so I opened PowerShell and ran `Start-Service -Name "MongoDB"` to start MongoDB.
6. Then I had to edit my `config.json` file to change `"mongoURL": "mongodb://localhost:27017/sugar"` to `"mongoURL": "mongodb://127.0.0.1:27017/sugar"`.
7. Then I ran `npm run start` to run the API with no issues and went to http://localhost:7777/ to see the API
8. Then I started the APP by by going into the app folder `cd ./my-monkeys/app` and running `npm i` and `npm run start`.
9. Then I had an issue with the page not loading, so I went into PowerShell again and ran `$env:NODE_OPTIONS="--openssl-legacy-provider"
npm run dev` to fix the APP's compatibility issue with my node.js installation.
10. Then in PowerShell, I ran `npm run dev` and went to http://localhost:3000/ to see the Sugar Generate Index Page