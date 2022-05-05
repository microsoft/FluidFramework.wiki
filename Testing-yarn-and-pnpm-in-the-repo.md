_Last updated 2022-05-04_

You can try out preliminary yarn and pnpm in the repository by checking out the `yarn` and `pnpm` branches from the core repo. **You should not do any 'real work' using either of these branches until further notice.** If you run into any issues please ping @tylerbutler.

## yarn set up

1. Check out the `yarn` branch: `git checkout yarn`
1. Install yarn globally: `npm i -g yarn`
1. Install dependencies with midgard-yarn: `yarn install-strict`

## pnpm set up

1. Check out the `pnpm` branch: `git checkout pnpm`
1. Install pnpm globally: `npm i -g pnpm@^6` (v7 is new and isn't working with Nx at the moment)
1. Install dependencies using pnpm: `pnpm i`

## Running build tasks

To run a task for a project, use `pnpm nx`/`yarn nx`:

    pnpm nx build @fluidframework/map

That will automatically run the `build` task for @fluidframework/map and any upstream tasks needed.

To run a task for all projects across the repo, use `pnpm nx run-many --all`/`yarn nx run-many --all`:

    pnpm nx run-many --all --target=build

You can pass `--parallel=N` to set a parallelization value (default 7). You can build multiple projects by passing the projects by name: `--projects=@fluidframework/azure-client,fluid-framework`

## Known issues

- [Known issues on yarn branch #9941](https://github.com/microsoft/FluidFramework/issues/9941)
- [Known issues on pnpm branch #10102](https://github.com/microsoft/FluidFramework/issues/10102)