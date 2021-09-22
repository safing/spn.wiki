_Disclaimer_: Please keep in mind that the SPN is in _pre-alpha_ testing. This means that it is in no way suitable for production use or for sensitive data. While we don't keep logs, there might be malfunction that leak data. Also, there are still a lot of features that are missing in order to reach the advertised functionality.

## Testing Goals

- Portmaster `v0.5.2` / SPN `v0.2.3`: Testing connectivity to the primary SPN Hub. If you see `Connected to <IP>` in the Dashboard everything we expect to work actually works!

## Known Issues

- The client may select an exit hub that is currently offline or not reachable.
- Lots of concurrent connections break the client. Eg. browsing to "big" websites.

updated for v0.2.3

## Planned Features

In no particular order:
- Improve connection state handling
- Improve routing map: add status to all hubs in map, only regard reachable hubs for routing
- Routing profiles and routing guarantees (currently we only route on fastest path without constraints)
- UDP support
- Support for community hosted hubs
- Improve link level packaging

