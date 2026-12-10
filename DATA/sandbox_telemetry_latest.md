# sandbox_telemetry_parse — 2026-12-10 11:31:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3687151 lines=8163
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8147 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8147} |
| `chromeGpuPssKb` | {'int': 8147} |
| `chromeOtherPssKb` | {'int': 8147} |
| `chromeProcesses` | {'int': 8147} |
| `chromeProfiles` | {'int': 8147} |
| `chromeRendererMaxPssKb` | {'int': 8147} |
| `chromeRendererPssKb` | {'int': 8147} |
| `chromeRenderers` | {'int': 8147} |
| `chromeTabs` | {'int': 8147} |
| `chromeTabsProbedProfiles` | {'int': 8147} |
| `chromeUtilityPssKb` | {'int': 8147} |
| `desktopPssKb` | {'int': 8147} |
| `hostPssKb` | {'int': 8147} |
| `kind` | {'str': 8147} |
| `memAvailableKb` | {'int': 8147} |
| `memTotalKb` | {'int': 8147} |
| `otherPssKb` | {'int': 8147} |
| `processes` | {'int': 8147} |
| `pssFallbackProcesses` | {'int': 8147} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
