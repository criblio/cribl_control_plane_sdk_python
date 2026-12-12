# AuthTypeOptionsPackInstallInfo

Scheme the <code>secret</code> is presented with: <code>basic</code> for HTTP Basic from a <code>credentials</code> secret, <code>bearer</code> for a bearer token from a <code>text</code> secret. Present whenever <code>secret</code> is.

## Example Usage

```python
from cribl_control_plane.models import AuthTypeOptionsPackInstallInfo

value = AuthTypeOptionsPackInstallInfo.BASIC

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name     | Value    |
| -------- | -------- |
| `BASIC`  | basic    |
| `BEARER` | bearer   |