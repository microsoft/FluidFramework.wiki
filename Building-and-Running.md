## Building Client Code

The only pre-requisites for building and running Fluid Framework code from the repo are:

* [Node v12.x](https://nodejs.org/en/download/)
* [Git LFS](https://git-lfs.github.com/) (included by default with most Git installations, for extra test collateral)

Optional:

* [Docker](https://www.docker.com/get-started) (only required for running the `routerlicious` server docker image locally, not needed for just running client component packages)

With these dependencies installed, simply navigate to the FluidFramework directory and run the following two commands:
```bash
npm install
npm run build:fast
```
This will automatically install all dependency packages, and then build & compile the entire FluidFramework codebase. 

When it has successfully finished, your output will look similar to this

![First Build](contributing/first-build.PNG)

The first time you run these commands, they will take some time as it is downloading all of the dependencies and setting up symlinks for the local packages to be able to use them. Any subsequent runs should be much faster.

`npm install` will only re-download packages that were not present locally or ones that were updated

`npm run build:fast` will only re-compile code that has been edited, and any code that is dependent on the edited code. It will skip the tasks for any unedited code.

## Running Client Code

### Running a Specific Component

1. Navigate to the specific component directory from the repo root, i.e. for `Clicker` this is
```bash
cd ./components/examples/clicker
```
2. Start the component
```bash
npm run start
```
3. Open you browser and navigate to the http://localhost:8080 to see two renders of `Clicker` side-by-side. The two represent two different clients rendering `Clicker` using a local in-memory server. 

You can think of the user on the left as User A and the right as User B. When one user clicks, the clicker increments for both users since it is a synced Fluid component. This allows you to quickly test cross-client behavior locally without needing a second device.

You will also have noticed that something got added to the URL and it looks similar to "http://localhost:8080/second-hand-shop". The bit after "http://localhost:8080/" is a random string used to represent different sessions.

That's why, if you refresh the page using the same URL, you will see that the `Clicker` count is persistent since it reloads the same session.

To load a new session, simply change the string or remove it all together. You will see that on the new page, `Clicker` once again starts from 0.

4. To open another component simultaneously, just navigate to its directory in a separate terminal window and run `npm run start` again. It will now load the second component in http://localhost:8081 since 8080 is already in use.

### Editing Components

You can dynamically edit components while they are running! Simply run the component as described above, using `npm run start` and edit away!

#### Single Package Changes

As long as the changes are local to the component package itself, the script running the component will automatically recompile when you save your changes and refresh with your updates.

It's usually a good idea to update the string at the end of your "http://localhost:8080/" URL after this as the older session storage may be corrupted from your older code. Starting a new session by changing the string will give you a clean environment.

#### Cross-Package Changes

If you are editing code across multiple packages, you will need to run `npm run build:fast` again to have your component pick these changes up. 

`Clicker`, for example, has dependencies on the `@fluidframework/aqueduct` package. If we modified code in `aqueduct` and we needed `Clicker` to pick these up, simply re-run `npm run build:fast` from the repo root.

If this is not the first build, it will only re-build `@fluidframework/aqueduct` and any packages that depend on it (including `Clicker`). All other packages will be ignored as there is no change there.

## Building and Running Server Code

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

1. Navigate to the `getkeys` directory from the repo root and run the following commands which will ask you to authenticate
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

1. Navigate to the `getkeys` directory from the repo root and run the following commands which will ask you to authenticate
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