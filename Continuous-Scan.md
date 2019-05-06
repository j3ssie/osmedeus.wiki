By default, Osmedeus will automatically detect which command was done and reduce time to run on the same target. If you really wanna run it again just using `-f` options to force rerun anything.

### Rerun the same target but want to keep the old output
Using `-w new_workspace_folder name` or navigate to workspaces folder and rename the old target result folder

### Continuous Scan
Get any error or network interrupt just `Ctrl+C` and rerun exactly your previous command.

### Only rerun specify a module

You can even custom your routine and rerun for specific modules. For example, only rerun Screenshot module.

```
...
def normal(options):
    ...

    #Change the force option to True
    options['FORCE'] == 'True'

    ###Screenshot the target
    screenshot.ScreenShot(options)

    #Change the force option to False
    options['FORCE'] == 'False'

    ...
```