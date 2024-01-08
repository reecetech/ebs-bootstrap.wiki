# Mode

```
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

### `prompt`

### `force`

# Format

```
devices:
  /dev/xvdf:
    fs: <filesystem>
```

### `ext4`

### `xfs`

# Label

```
devices:
  /dev/xvdf:
    label: <string>
```

# Resize

## Resize File System

```
defaults:
  resizeFs: <bool>
devices:
  /dev/xvdf:
    resizeFs: <bool>
```

```
sudo ebs-bootstrap -resize-fs <bool>
```

## Resize Threshold

```
defaults:
  resizeThreshold: <float>
devices:
  /dev/xvdf:
    resizeThreshold: <float>
```

```
sudo ebs-bootstrap -resize-threshold <float>
```

# Mount

## Mount Point

```
devices:
  /dev/xvdf:
    mountPoint: <string>
```

## Mount Options

```
defaults:
  mountOptions: <string>
devices:
  /dev/xvdf:
    mountOptions: <string>
```

```
sudo ebs-bootstrap -mount-options <string>
```

## Remount

```
defaults:
  remount: <bool>
devices:
  /dev/xvdf:
    remount: <bool>
```

```
sudo ebs-bootstrap -remount <bool>
```
