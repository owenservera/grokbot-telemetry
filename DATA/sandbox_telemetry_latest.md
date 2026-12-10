# sandbox_telemetry_parse — 2026-12-10 19:16:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3844454 lines=8512
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8494 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8494} |
| `chromeGpuPssKb` | {'int': 8494} |
| `chromeOtherPssKb` | {'int': 8494} |
| `chromeProcesses` | {'int': 8494} |
| `chromeProfiles` | {'int': 8494} |
| `chromeRendererMaxPssKb` | {'int': 8494} |
| `chromeRendererPssKb` | {'int': 8494} |
| `chromeRenderers` | {'int': 8494} |
| `chromeTabs` | {'int': 8494} |
| `chromeTabsProbedProfiles` | {'int': 8494} |
| `chromeUtilityPssKb` | {'int': 8494} |
| `desktopPssKb` | {'int': 8494} |
| `hostPssKb` | {'int': 8494} |
| `kind` | {'str': 8494} |
| `memAvailableKb` | {'int': 8494} |
| `memTotalKb` | {'int': 8494} |
| `otherPssKb` | {'int': 8494} |
| `processes` | {'int': 8494} |
| `pssFallbackProcesses` | {'int': 8494} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
