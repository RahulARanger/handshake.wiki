# CodeQL Local Setup

CodeQL scans our handshake repo. for security checks, it runs periodically (weekly) on our master branch, and for every PR raised or pushes for `master`.

> Currently, I have not added automation scripts to fasten our local setup, so it would involve some time-consuming manual tasks. 


## Why you might need local setup?

Some (ALL) of the bugs raised by CodeQL are some serious trial and error methods for testing fixes. so, it's good to test it locally instead of spamming remote branches.

## Steps for js/ts codebase

1. Download CodeQL CLI from [CodeQL Release Page](https://github.com/github/codeql-action/releases)
> when done. you can follow the rest of the steps from [docs](https://docs.github.com/en/code-security/codeql-cli/getting-started-with-the-codeql-cli/setting-up-the-codeql-cli). 

I downloaded the package, extracted it into a folder, and then used `codeql.exe` this was my command, `"Downloads\codeql\codeql.exe" create js-ts-db --language=javascript-typescript` you can change the path of codeql executable.

2. Don't worry, all of the auto-generated files are ignored. unless you name the db other than `js-ts-db`

3. Explore this [Queries list](https://docs.github.com/en/code-security/code-scanning/managing-your-code-scanning-configuration/javascript-typescript-built-in-queries). 
4. Copy the required `.ql` file inside the `codeql-defaults-queries-js-or-ts/`
5. using CodeQL Extension you can add the database from local folder and select `js-ts-db`
![image](https://github.com/RahulARanger/handshake/assets/57987728/e5fac92b-8a81-41b0-a5fa-d448cab8928b)
6. Once done, you can run the queries and test the bug side by side

## Reference:
* [Code QL Setup for VSCode](https://codeql.github.com/docs/codeql-for-visual-studio-code)
* [CodeQL CLI Setup on your machine](https://docs.github.com/en/code-security/codeql-cli/getting-started-with-the-codeql-cli/about-the-codeql-cli)