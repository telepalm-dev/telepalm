# Operations overview

A preview of the operations an agent will use. Names and shapes may change before release.

| Operation | What it does |
|---|---|
| `get_device` | The device's kind, screen size and who holds its lease |
| `acquire_device` | Take the lease; refused while another agent holds it |
| `release_device` | Give the lease back |
| `screenshot` | The current screen, in a fixed coordinate space |
| `left_click` | Click or tap at a point in that space |
| `type` | Type text into the focused field |
| `key` | Press a key or a key combination |

Every call carries a request id. Retrying with the same id returns the recorded result rather than acting twice. Calls from an agent that no longer holds the lease are refused.
