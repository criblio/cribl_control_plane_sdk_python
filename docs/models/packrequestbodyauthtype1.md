# PackRequestBodyAuthType1

How to present the secret: basic sends a username and password secret as HTTP Basic, bearer sends a text secret as a bearer token. Required whenever a secret is set. A Git source accepts basic only.

## Example Usage

```python
from cribl_control_plane.models import PackRequestBodyAuthType1

value = PackRequestBodyAuthType1.BASIC

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name     | Value    |
| -------- | -------- |
| `BASIC`  | basic    |
| `BEARER` | bearer   |