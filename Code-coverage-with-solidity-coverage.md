# Code coverage with solidity-coverage

Website: [solidity-coverage](https://github.com/sc-forks/solidity-coverage)

## Run
Make sure you are **NOT** running testrpc. The tool will start its own version.
```
npm run coverage
```
This will longer than just running the tests normally.

## Gas issue
The tool greatly increases gas usage, which breaks our gas limitation for external contract calls. For now, this will break the broker tests. If you want these tests to work you will have to increase the gas limit for these calls manually for now.

## Admin rights needed?
You may have to run with admin rights. On Ubuntu 18.04 I have to run with sudo for some reason, otherwise I see errors that the tool cannot create folders/files.