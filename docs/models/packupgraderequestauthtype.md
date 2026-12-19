# PackUpgradeRequestAuthType

Scheme to present <code>secret</code> with, and so which secret to accept: <code>basic</code> sends HTTP Basic from a <code>credentials</code> secret, <code>bearer</code> sends a bearer token from a <code>text</code> secret. Required whenever <code>secret</code> is given, and rejected without it. A <code>git+</code> source accepts <code>basic</code> only.

## Example Usage

```python
from cribl_control_plane.models import PackUpgradeRequestAuthType

value = PackUpgradeRequestAuthType.BASIC

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name     | Value    |
| -------- | -------- |
| `BASIC`  | basic    |
| `BEARER` | bearer   |