# sandbox_telemetry_parse — 2026-12-09 08:59:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3151618 lines=6978
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6964 |
| `egress_tunnel` | 9 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 6964} |
| `chromeGpuPssKb` | {'int': 6964} |
| `chromeOtherPssKb` | {'int': 6964} |
| `chromeProcesses` | {'int': 6964} |
| `chromeProfiles` | {'int': 6964} |
| `chromeRendererMaxPssKb` | {'int': 6964} |
| `chromeRendererPssKb` | {'int': 6964} |
| `chromeRenderers` | {'int': 6964} |
| `chromeTabs` | {'int': 6964} |
| `chromeTabsProbedProfiles` | {'int': 6964} |
| `chromeUtilityPssKb` | {'int': 6964} |
| `desktopPssKb` | {'int': 6964} |
| `hostPssKb` | {'int': 6964} |
| `kind` | {'str': 6964} |
| `memAvailableKb` | {'int': 6964} |
| `memTotalKb` | {'int': 6964} |
| `otherPssKb` | {'int': 6964} |
| `processes` | {'int': 6964} |
| `pssFallbackProcesses` | {'int': 6964} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
