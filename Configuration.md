# Mode

```
# Required:      false
# Default Value: "healthcheck"
---
defaults:
  mode: <mode>
devices:
  /dev/xvdf:
    mode: <mode>
```

```
sudo ebs-bootstrap -mode <mode>
```

### `healthcheck`

In the `healthcheck` mode, `ebs-bootstrap` is configured to reject any proposed modifications to a block device, ensuring a more secure environment. This hardened mode is particularly valuable for block devices containing sensitive data related to stateful workloads, as it prevents unintended alterations. If you're cautious about allowing `ebs-bootstrap` to autonomously manage your block devices, this mode provides a safer alternative by inhibiting automatic changes.

### `prompt`

In `prompt` mode, `ebs-bootstrap` requires user approval for each change to optimise the block device configuration. This mode ensures a balance between automated suggestions and manual control. Following this, `healthcheck` mode can act as a safeguard, preventing any modifications to protect the block device's integrity, especially useful for sensitive data. This approach combines proactive updates with a protective layer to maintain device stability.

```
[~] sudo /usr/local/sbin/ebs-bootstrap -mode=prompt
🟠 Formatting larger disks can take several seconds ⌛
🟣 Would you like to format /dev/nvme1n1 to ext4? (y/n): y
⭐ Successfully formatted /dev/nvme1n1 to ext4
🟠 Certain file systems require that devices be unmounted prior to labeling
🟣 Would you like to label device /dev/nvme1n1 to 'stateful'? (y/n): n
🔴 Refused to label /dev/nvme1n1 to 'stateful'
```

### `force`

In `force` mode, `ebs-bootstrap` operates with full autonomy to make changes to a block device, aiming for the best possible outcome. It proactively works towards the desired state of the device, which may include executing configuration changes that could be unexpected by the operator. For instance, to relabel an `xfs` file system, `ebs-bootstrap` might unmount the block device as part of its process. By selecting `force` mode, you authorise `ebs-bootstrap` to act independently, within reasonable bounds. It will not perform extreme actions like erasing or replacing a block device's existing file system. This mode is designed for scenarios where automated, decisive action is preferred over manual oversight.

# Format

```
# Required: true
---
devices:
  /dev/xvdf:
    fs: <filesystem>
```

This attribute defines the target file system for a block device. `ebs-bootstrap` will format a block device only if it is unformatted. It is designed to refuse any attempts to alter an existing file system on a block device, ensuring data integrity and system stability.

**Supported File Systems:**
* `ext4`
* `xfs`

# Label

```
# Required: false
---
devices:
  /dev/xvdf:
    label: <string>
```

This attribute determines the label to be applied to a block device's file system. It's important to consider file system-specific constraints, such as label length limitations. For instance, the `xfs` file system restricts labels to a maximum of `12` characters. `ebs-bootstrap` will reject any label that exceeds these limits.

```
[~] cat config.yml
devices:
  /dev/xvdf:
    label: length-exceeds-16-characters

[~] sudo ./ebs-bootstrap -mode force -config config.yml
🔴 /dev/xvdf: Label 'length-exceeds-16-characters' exceeds the maximum 12 character length for the xfs file system
```

# Resize

## Resize File System

```
# Required:      false
# Default Value: false
---
defaults:
  resizeFs: <bool>
devices:
  /dev/xvdf:
    resizeFs: <bool>
```

```
sudo ebs-bootstrap -resize-fs <bool>
```

This attribute indicates the need to resize a block device. In the absence of a `resize-threshold` value, `ebs-bootstrap` will **always** attempt to resize the block device. Given that the resize commands for supported file systems are idempotent, this default behaviour is typically not problematic. For a smarter resizing process, it's advisable to pair this attribute with the `resize-threshold` parameter, allowing for more nuanced control over when resizing occurs.

## Resize Threshold

```
# Required:      false
# Default Value: 0
---
defaults:
  resizeThreshold: <float>
devices:
  /dev/xvdf:
    resizeThreshold: <float>
```

```
sudo ebs-bootstrap -resize-threshold <float>
```

This attribute dictates when to resize a block device, based on a specified percentage of used space. Setting this threshold at `100`% risks the device reaching full capacity without accounting for file system overhead, leading to potential operational issues. An optimal setting of around `99.999`% is recommended, as it triggers resizing just before full capacity, effectively managing space while accommodating file system overhead, particularly in larger block devices.

# Mount

## Mount Point

```
# Required: false
---
devices:
  /dev/xvdf:
    mountPoint: <string>
```

This attribute designates the mount point for a block device. Should the specified directory not exist, `ebs-bootstrap` will attempt to create it recursively. Since `ebs-bootstrap` usually runs as the root user, any child directories it creates will be owned by the `root` user and group, and will have their file permissions set to `0755`. These permissions allow users and groups associated with your applications to navigate the directory hierarchy to access the mount point.

## Mount Options

```
# Required:      false
# Default Value: "defaults"
---
defaults:
  mountOptions: <string>
devices:
  /dev/xvdf:
    mountOptions: <string>
```

```
sudo ebs-bootstrap -mount-options <string>
```

This attribute defines the mount options to be used with any `mount` command executed by `ebs-bootstrap`. It is important to understand that modifying this attribute does not automatically trigger a remount of the block device. Therefore, users should be aware that changes to mount options will only take effect during the subsequent mounting processes and not immediately upon alteration of this attribute.

## Remount

```
# Required:      false
# Default Value: false
---
defaults:
  remount: <bool>
devices:
  /dev/xvdf:
    remount: <bool>
```

```
sudo ebs-bootstrap -remount <bool>
```

This attribute determines if a block device should be consistently remounted to ensure alignment with the current configuration. When enabled, it guarantees that the specified mount options in the configuration are always reflected in the active mount of the block device.

## User and Group

```
# Required: false
---
devices:
  /dev/xvdf:
    user: <string | int>
    group: <string | int>
```

This section specifies the ownership of the mount point, allowing users to define both the user and group that will own it. These attributes accept either the name or the ID of the user/group. This functionality is particularly important for workloads that necessitate the mount point being owned by a specific service account. `ebs-bootstrap` includes a validation mechanism to verify the existence of the specified user or group, ensuring that the ownership settings are applied to valid entities.

## Permissions

```
# Required: false
---
devices:
  /dev/xvdf:
    permissions: <octal>
```

This configuration sets the access permissions for the mount point using an octal value. It ensures that the mounted block device maintains the desired security and access levels, essential in controlled environments. Additionally, permissions can be specified in either octal (`0755`) or more generally as a decimal format (`755`), providing flexibility to suit various operational needs.

# Config

```
sudo ebs-bootstrap -config <string>
```

By default, `ebs-bootstrap` reads its configuration from `/etc/ebs-bootstrap/config.yml`. To use a different configuration file, override this default by specifying a file path with the `-config` parameter.
