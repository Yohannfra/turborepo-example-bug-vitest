Steps to reproduce the bug

```bash
$ pnpm install

$ pnpm run test
```

Error log

```bash
➜  turborepo-example-bug-vitest git:(master)
$ pnpm run test

> demo@0.0.0 test /home/me/Desktop/Projects/Opensource/turborepo-example-bug-vitest
> vitest run


 RUN  v4.0.4 /home/me/Desktop/Projects/Opensource/turborepo-example-bug-vitest

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯ Unhandled Errors ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯

Vitest caught 1 unhandled error during the test run.
This might cause false positive tests. Resolve unhandled errors to make sure your tests are not affected.

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯ Unhandled Error ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯
Error: Projects "lib" and "server" have different 'maxWorkers' but same 'sequence.groupId'.
Provide unique 'sequence.groupId' for them.
 ❯ node_modules/.pnpm/vitest@4.0.4_@vitest+ui@4.0.4/node_modules/vitest/dist/chunks/cli-api.BxbUFDR6.js:7127:10
 ❯ groupSpecs node_modules/.pnpm/vitest@4.0.4_@vitest+ui@4.0.4/node_modules/vitest/dist/chunks/cli-api.BxbUFDR6.js:7112:8
 ❯ executeTests node_modules/.pnpm/vitest@4.0.4_@vitest+ui@4.0.4/node_modules/vitest/dist/chunks/cli-api.BxbUFDR6.js:6983:115
 ❯ node_modules/.pnpm/vitest@4.0.4_@vitest+ui@4.0.4/node_modules/vitest/dist/chunks/cli-api.BxbUFDR6.js:10697:6
 ❯ Vitest.runFiles node_modules/.pnpm/vitest@4.0.4_@vitest+ui@4.0.4/node_modules/vitest/dist/chunks/cli-api.BxbUFDR6.js:10716:7
 ❯ Vitest.start node_modules/.pnpm/vitest@4.0.4_@vitest+ui@4.0.4/node_modules/vitest/dist/chunks/cli-api.BxbUFDR6.js:10630:98
 ❯ startVitest node_modules/.pnpm/vitest@4.0.4_@vitest+ui@4.0.4/node_modules/vitest/dist/chunks/cli-api.BxbUFDR6.js:11446:8
 ❯ start node_modules/.pnpm/vitest@4.0.4_@vitest+ui@4.0.4/node_modules/vitest/dist/chunks/cac.39_DDnyx.js:1297:107
 ❯ CAC.run node_modules/.pnpm/vitest@4.0.4_@vitest+ui@4.0.4/node_modules/vitest/dist/chunks/cac.39_DDnyx.js:1284:32

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯


 Test Files  no tests
      Tests  no tests
     Errors  1 error
   Start at  17:36:24
   Duration  4ms (transform 0ms, setup 0ms, collect 0ms, tests 0ms, environment 0ms, prepare 0ms)

 ELIFECYCLE  Test failed. See above for more details.
```
