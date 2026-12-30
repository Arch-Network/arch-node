# Docker

This folder contains docker images than can be used as starting point for running your arch-network node.

## Requirements:
- [Docker](https://www.docker.com/)

## Running arch-node

- Clone this git repository and `cd` into the `docker` folder. You'll find a `compose.yaml` file.
- Edit the file to suit your environment. Set the `BITCOIN_RPC_*` values for your Bitcoin node. The Compose file uses `host.docker.internal` to reach a Bitcoin node running on the Docker host; if Bitcoin runs in another Compose service, use that service name instead. The `extra_hosts` entry enables the host name on Linux Docker Engine.
- To start `arch-node`, run `docker compose pull` followed by `docker compose up`.

---

# Troubleshooting
#### Common errors and their solution.

___
### Error: Could not find node matching this node's pubkey on the boot node's node list

This error is caused because your node has not been identified by the network boot node. You must provide your node public RPC endpoint (IP, port) to the boot node administrator. After the administrator confirms that your node endpoint has been added to the node list, restart `arch-node`.
___
