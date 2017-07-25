These tags are used in comments to indicate various things:

| Tag  | Description | Example |
|------|-------------|---------|
| `HACK:` | Ugly hack that needs removal.  Mostly for backward compatibility with BWCTL while that lasts.| `# HACK: Remove this later.`|
| `LICENSE:` | Code from elsewhere reused under license| `# LICENSE: MIT`|
| `PORT:` | Portability issue| `# PORT: This only works on Linux`|
| `PYTHON3:` | Python 3.x transition issue| `# PYTHON3: Use new-style structure`|
| `TODO:` | Something that needs to be done or handled | `# TODO: Validate this value`|


## Known Hacks

The following hacks are known to be in pScheduler and are tagged accordingly:

`BWCTLBC` - BWCTL Backward compatibility.  To be removed when support for BWCTL is dropped.
