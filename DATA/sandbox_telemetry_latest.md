# sandbox_telemetry_parse — 2026-12-08 22:24:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2942256 lines=6515
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6501 |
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
| `chromeBrowserPssKb` | {'int': 6501} |
| `chromeGpuPssKb` | {'int': 6501} |
| `chromeOtherPssKb` | {'int': 6501} |
| `chromeProcesses` | {'int': 6501} |
| `chromeProfiles` | {'int': 6501} |
| `chromeRendererMaxPssKb` | {'int': 6501} |
| `chromeRendererPssKb` | {'int': 6501} |
| `chromeRenderers` | {'int': 6501} |
| `chromeTabs` | {'int': 6501} |
| `chromeTabsProbedProfiles` | {'int': 6501} |
| `chromeUtilityPssKb` | {'int': 6501} |
| `desktopPssKb` | {'int': 6501} |
| `hostPssKb` | {'int': 6501} |
| `kind` | {'str': 6501} |
| `memAvailableKb` | {'int': 6501} |
| `memTotalKb` | {'int': 6501} |
| `otherPssKb` | {'int': 6501} |
| `processes` | {'int': 6501} |
| `pssFallbackProcesses` | {'int': 6501} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
