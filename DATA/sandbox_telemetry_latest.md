# sandbox_telemetry_parse — 2026-12-04 03:51:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=718156 lines=1596
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1586 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1586} |
| `chromeGpuPssKb` | {'int': 1586} |
| `chromeOtherPssKb` | {'int': 1586} |
| `chromeProcesses` | {'int': 1586} |
| `chromeProfiles` | {'int': 1586} |
| `chromeRendererMaxPssKb` | {'int': 1586} |
| `chromeRendererPssKb` | {'int': 1586} |
| `chromeRenderers` | {'int': 1586} |
| `chromeTabs` | {'int': 1586} |
| `chromeTabsProbedProfiles` | {'int': 1586} |
| `chromeUtilityPssKb` | {'int': 1586} |
| `desktopPssKb` | {'int': 1586} |
| `hostPssKb` | {'int': 1586} |
| `kind` | {'str': 1586} |
| `memAvailableKb` | {'int': 1586} |
| `memTotalKb` | {'int': 1586} |
| `otherPssKb` | {'int': 1586} |
| `processes` | {'int': 1586} |
| `pssFallbackProcesses` | {'int': 1586} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
