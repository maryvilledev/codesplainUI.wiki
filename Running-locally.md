Running locally requires very little configuration.

1. Clone the repo `git clone https://github.com/maryvilledev/codesplainUI.git`.
2. Install [yarn](https://yarnpkg.com/en/docs/install).
3. In the repo directory, install all required dependencies `yarn install`.
4. Create a file called `.env` and enter the following as it's contents.
```
PORT=8080
REACT_APP_CLIENT_ID=f86ac0940aa0de740069
REACT_APP_API_URL=https://api.codesplain.io/sandbox
```
5. `yarn start` will create a dev server.