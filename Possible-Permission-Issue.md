If ToolsBoXWeb fails to start or cannot access its executable, the issue may be related to file permissions.

This is particularly likely if you are using the example `systemd` service file provided in our GitHub repository. The example is configured with restrictive security settings, which may prevent the service from accessing the directory containing the ToolsBoXWeb binary.

### How to Fix

Make sure the executable has the appropriate permissions by running:

```
chmod 755 /path/to/your/binary
```

For example, on our own server, the ToolsBoXWeb binary is located at `/opt/tbxm/server`, so we use:

```
chmod 755 /opt/tbxm/server
```

This grants the file owner read, write, and execute permissions, while allowing other users to read and execute it.

**Note:** If the issue persists, make sure the service user also has permission to access every parent directory in the binary's path.

### Example

The screenshot below shows an example of the permission configuration on our server.

<img width="961" height="1028" alt="image" src="https://github.com/user-attachments/assets/f70fd5c1-2eed-40e9-a61c-3e449d1c8c5a" />