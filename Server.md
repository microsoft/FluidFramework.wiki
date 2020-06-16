### Requirements

* [Docker](https://www.docker.com/get-started)  

### Running a Local Tinylicious Server

1.	Navigate to the `./server/tinylicious` directory and build it.  

```bash
npm i
npm run build
```

NOTE: You will get some errors on install from `kafka-node` if you don't have Python, Visual Studio, and Desktop Development with C++ Workload installed – these are safe to ignore, since they are from an optional dependency ([more info](https://www.npmjs.com/package/kafka-node#what-are-these-node-gyp-and-snappy-errors)).

2. If the build succeeds, start the `tinylicious` server

```bash
npm start
```

3. Now, we can run components against this server. We will use `Clicker` as an example. Navigate to the `Clicker` directory and start the component using the `start:tinylicious` command

```bash
cd ./components/examples/clicker
npm run start:tinylicious
```

This command is running the following script for reference
```bash
webpack-dev-server --config webpack.config.js --package package.json --env.mode tinylicious
```

4. Now navigate to http://localhost:8080 to see `Clicker` running on `tinylicious`

NOTE:  `tinylicious` stores persisted data on your filesystem at `/var/lib/tinylicious`.  On Windows, this will be `C:/var/lib/tinylicious`.  If you want to clear everything and start fresh, then shut down `tinylicious` and delete that folder.  The next time you start `tinylicious` everything should be as new.

### Running a Routerlicious Server 

This is the same server as https://www.wu2.prague.office-int.com/ (and other instances).
This includes the server backend (the Fluid ordering service, etc.) and the web front-end gateway 
This will download and build the image that is deployed, and run it locally.

1. Go to Docker settings and allocate at least 4 cores and 4GB Memory.

![Docker Setup](contributing/docker.png)

2. Navigate to the repo root. And run `npm start`  (No need to build)

3. If this succeeds, you can open your browser (preferably Chrome or new Microsoft Edge for ease of debugging) and navigate to http://localhost:3000 and test a component against it

### Using a Local Routerlicious Server For Testing

1. Navigate to the getkeys directory from the repo root and run the following commands which will ask you to authenticate
###### (Only needs to be done once, can be skipped in the future) 
```bash
cd tools/getkeys
npm i
npm start
```

2. After you authenticate, start the docker `routerlicious` server (see instructions above)

3. Navigate to the component directory (i.e. `Clicker`) from the root and run the following
```bash
cd components/examples/clicker 
npm run start:docker
```
4. Navigate to http://localhost:8080 and the component should be running against the local Docker `routerlicious` server

### Using a Deployed Routerlicious Server For Testing

1. Navigate to the getkeys directory from the repo root and run the following commands which will ask you to authenticate
###### (Only needs to be done once, can be skipped in the future) 
```bash
cd tools/getkeys
npm i
npm start
```

2. Navigate to the component directory (i.e. `Clicker`) from the root and run the following
```bash
cd components/examples/clicker 
npm run start:r11s
```

3. Navigate to http://localhost:8080 and the component should be running against the deployed `routerlicious` server