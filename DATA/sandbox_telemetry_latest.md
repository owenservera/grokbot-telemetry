# sandbox_telemetry_parse — 2026-12-04 12:52:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=886503 lines=1970
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1958 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 1958} |
| `chromeGpuPssKb` | {'int': 1958} |
| `chromeOtherPssKb` | {'int': 1958} |
| `chromeProcesses` | {'int': 1958} |
| `chromeProfiles` | {'int': 1958} |
| `chromeRendererMaxPssKb` | {'int': 1958} |
| `chromeRendererPssKb` | {'int': 1958} |
| `chromeRenderers` | {'int': 1958} |
| `chromeTabs` | {'int': 1958} |
| `chromeTabsProbedProfiles` | {'int': 1958} |
| `chromeUtilityPssKb` | {'int': 1958} |
| `desktopPssKb` | {'int': 1958} |
| `hostPssKb` | {'int': 1958} |
| `kind` | {'str': 1958} |
| `memAvailableKb` | {'int': 1958} |
| `memTotalKb` | {'int': 1958} |
| `otherPssKb` | {'int': 1958} |
| `processes` | {'int': 1958} |
| `pssFallbackProcesses` | {'int': 1958} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
