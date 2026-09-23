# Sheh CLI Documentation

Shell Exposed HTTP uses an independent command line engine and parsing, similar to Git-style commands.

## Usage

```bash
sheh [global-options] <command> [options] [<args>]
```

### Examples:

```bash
sheh help server
sheh server --port=9080
sheh shell
sheh --version
```


## Global Options

* `-h, --help`: Show help information
* `-v, --version`: Display Shell Exposed HTTP version
* `-f, --font <FONT>`: Change xterm displaying font on runtime, default is monospace. This global option only read font-family name string, it is unable to read any font files 

## Commands

### `server`
Starts the local HTTP server instance. This allow you to use your terminal through the browser

**Default Port** is set to `8080`, and increment PORT by one when the default is busy.

**Command Flags:**
* `--port <PORT>`: Set a custom port for the server instance on launch.

### `shell`
Prints the detected command line interpreter then exit.

---

