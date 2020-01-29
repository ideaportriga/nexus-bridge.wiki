Compiling the Nexus Bridge is **optional**. 

If you would like to compile the Nexus Bridge per your requirements, follow the steps below.

### Prerequisites
To compile the project you need [Node.js](https://nodejs.org/en/) to be installed and the Nexus Bridge project to be cloned to your file system.

### Install dependencies

Go into the Nexus Bridge directory (/packages/nexus-bridge/)

```bash
yarn install
```

#### Build the project

```bash
yarn build
```

*Note: If you are on Windows, you can get the error `'rm' is not recognized as an internal or external command` trying to build. In this case you can compile in Microsoft Visual Studio Code using `bash` shell (for example, available in git installation)* 
