Welcome to the goq wiki!

# Downloading 
```bash
$ wget https://github.com/alfredwesterveld/goq/releases/download/0.0.1/qoq-darwin-0.0.1 # DARWIN
$ #or
$ wget https://github.com/alfredwesterveld/goq/releases/download/0.0.1/qoq-linux-0.0.1 # LINUX
$ #or
$ wget https://github.com/alfredwesterveld/goq/releases/download/0.0.1/qoq-windows-0.0.1.exe # WINDOWS
```
# Making executable

```bash
$ chmod +x <binary>
```

# Executing program

```bash
$ ./<binary>
```

# Testing

```bash
# in separate tab
$ curl http://localhost:1323/
Not Found
$ #test
$ curl http://localhost:1323http://www.google.nl # should print OK immediately
OK
$ # in tab we executed binary you should so html code
```