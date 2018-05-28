## Running in Docker

### Build the image
```bash
docker build -t bytom .
```

### Init bytom
```bash
docker run -v <Bytom/data/directory/on/host/machine>:/root/.bytom bytom:latest bytomd init --chain_id <chainId>
```

The default Bytom data directory (on the host) is:

+ Mac: `~/Library/Bytom`
+ Linux: `~/.bytom` 
+ Windows: `%APPDATA%\Bytom`

### Enter the iterative mode
```bash
docker run -it -p 9888:9888 -v <Bytom/data/directory/on/host/machine>:/root/.bytom bytom:latest
```

Then you can use bytomd and bytomcli following [Readme](https://github.com/Bytom/bytom/blob/master/README.md)

Use `exit` to exit Docker's iterative mode

### Daemon mode
For example,
```bash
docker run -d -p 9888:9888 -v <Bytom/data/directory/on/host/machine>:/root/.bytom bytom:latest bytomd node --web.closed --auth.disable
```

__To list the running containners and check their container id, image, corresponding command, created time, status, name and ports being used:__
```bash
docker container ls
```
or 
```bash
docker ps
```

__To execute a command inside a containner, for example:__
```bash
docker exec -it <containerId> bytomcli create-access-token <tokenId>
```

__To stop a running containner:__
```bash
docker stop <containerId>
```

__To remove a containner:__
```bash
docker rm <containerId>
```
