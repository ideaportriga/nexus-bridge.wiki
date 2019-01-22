### [Home](Home)

Compiling class is optional as there are compiled Nexus19 class versions available under project `dist` folder. However if you would like to compile Nexus19 class per your requirements, follow the steps below.

### Prerequisites
To compile the project you need `Node.js` to be installed and Nexus 19 project to be cloned.

### Install dependencies
```bash
npm install
```

#### Build the project
```bash
npm run dev
```
OR
```bash
npm run build
```

`npm run dev` generates the source maps. The compiled code is not uglified. It does not work in IE11.

`npm run build` uglifies the code, and does not generate the source maps. It is expected to work in IE11; however, at the moment of writing, it was not tested yet.

If you do `npm run dev`, check if path is specified correctly in `package.json` (`C:\Siebel\16.0.0.0.0\Client\public\SCRIPTS\siebel\custom`).

### [Home](Home)