Your mining machine will require the following ports to be open in order to mine on the TEA network. 

- 4001 
- 5001 
- 5998
- 8000 
- 8080 

You can check which ports are open on your machine using a tool like `nmap`:

- `sudo nmap localhost`

Or `lsof`:

- `lsof -i -P -n | grep LISTEN`

Or through a public checker:

- https://www.yougetsignal.com/tools/open-ports/

## Ports Needed by Each Service
### IPFS
- 4001
- (optional) 5001
- (optional) 8080

### OrbitDB

### Adapter
- 8000

### Client
- 5998