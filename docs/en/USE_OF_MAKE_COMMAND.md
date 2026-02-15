# Use of Make command

The `make` command is a handy tool that is generally included in all UNIX-like systems (GNU/Linux, macOS...).

This tool helps user to compile existing projects.

In this little documentation, you will learn how to use make command with a basic Makefile file (it's sound redundant, no?).

## Create an example file

You can use this file as a starter template.

```bash
test:
    # My first step!
    # My second step...
    echo "Hello, World!"

clean:
    # You CAN'T uninstall something if it is not INSTALLED into your system, no?
```

Name your file `Makefile`, it's pretty **important**!

## Execute your Makefile

Use this command to "compile" this project (it's normal if there is litteraly nothing, there is no project, after all...).

```bash
make
```

The output will be:
