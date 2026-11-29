# Flow Logix JBang Catalog

[JBang](https://www.jbang.dev/) aliases for Flow Logix tools. JBang downloads a suitable Java if needed.

## JStarter

[JStarter](https://docs.flowlogix.com/jstarter-cli), the Java and Jakarta EE project starter by Flow Logix, creates a complete, testable project.

```bash
jbang jstarter@flowlogix --help                 # run it
jbang app install jstarter@flowlogix            # install it as the jstarter command
jbang --fresh jstarter@flowlogix --version      # update it to a new release
```

If `jstarter` is not found after installing it, run `jbang app setup` once and open a new terminal.

`jbang-catalog.json` is updated automatically by each release, from [flowlogix/apps](https://github.com/flowlogix/apps). Please report problems there.
