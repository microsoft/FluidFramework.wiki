## Introduction

The goal of this page is to get you started with debugging your Fluid Framework code.

## Debugging using DevTools

This section is for dedicating client Fluid object code packages. We will be using Chromium Edge in these steps but the steps are the same for Chrome. To do so,

1. Run the Fluid object you are looking to test using these [steps](https://github.com/microsoft/FluidFramework/wiki/Client). If you are looking to test a dependency package, i.e. `@fluidframeworks/aqueduct`, you can also view its code when running a Fluid object package that depends on it, i.e. `@fluidframeworks/clicker`. To debug and test a dependency package in isolation, see this [section](https://github.com/microsoft/FluidFramework/wiki/Testing) on testing. 

2. After opening the Fluid object in the browser using `npm run start`, right click on the browser page and click on `Inspect` to open the DevTools. You should see something similar to this, in the case of `Clicker`
![Debug Client](./contributing/debug-client.PNG)

3. From here, you can navigate through your visual HTML elements in `Elements` and all of your source code in `Sources`.

4. To set up breakpoints in your code, navigate to `Sources` and press `Ctrl+P` or `Cmd+P` to open the search bar. Here, just type in name of the file you want to debug. Let's do `clicker/index.tsx`.
![Debug Search](./contributing/debug-search.PNG)
We can see that the search tool is really exhaustive and does most of the file path completion for us as we type. Just be careful to pick your `.tsx` & `.ts` files, and not the `.js` compiled versions, as the line-numbers and syntax on the `.js` files will not match your source code.

5. Clicking on this, we can now see our `Clicker` source code and set any breakpoints.
![Debug File](./contributing/debug-file.PNG)

6. Now, simply refresh your page and you will see that the breakpoints will start being hit.
![Debug File](./contributing/breakpoint-debug.PNG)

You can also similarly search for any dependency packages that `Clicker` requires and be able to set up breakpoints there as well. From here, just step through your code using the debug tools and investigate the variable states to search for issues.

For more information on using the debug console, please see [here](https://developers.google.com/web/tools/chrome-devtools/javascript/).

## Debugging using Fiddler

If you are more interested in monitoring network traffic to see what is happening as Fluid operations are transmitted through websockets, Fiddler is a good tool for this.

1. Install [Fiddler](http://fiddler2.com)
2. On the right panel select `Filters`

![Fiddler](./contributing/fiddler.png)

3. Select `Use Filters`
4. Select `Show only the following Hosts` from the second dropdown
5. Add `localhost` to the input 
6. Now, run your client Fluid object package using these [steps](https://github.com/microsoft/FluidFramework/wiki/Client). Once this opens up on `localhost:8080`, you should start seeing its network traffic.
7. Similarly, if you connect it to a local server instance using these [steps](https://github.com/microsoft/FluidFramework/wiki/Server), you will start seeing network traffic to it on `localhost:3000`.

For more information on using Fiddler, please see [here](https://docs.telerik.com/fiddler/Observe-Traffic/Tasks/ExamineWebTraffic).