# sandbox_telemetry_parse — 2026-12-08 09:46:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2695968 lines=5969
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5957 |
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
| `chromeBrowserPssKb` | {'int': 5957} |
| `chromeGpuPssKb` | {'int': 5957} |
| `chromeOtherPssKb` | {'int': 5957} |
| `chromeProcesses` | {'int': 5957} |
| `chromeProfiles` | {'int': 5957} |
| `chromeRendererMaxPssKb` | {'int': 5957} |
| `chromeRendererPssKb` | {'int': 5957} |
| `chromeRenderers` | {'int': 5957} |
| `chromeTabs` | {'int': 5957} |
| `chromeTabsProbedProfiles` | {'int': 5957} |
| `chromeUtilityPssKb` | {'int': 5957} |
| `desktopPssKb` | {'int': 5957} |
| `hostPssKb` | {'int': 5957} |
| `kind` | {'str': 5957} |
| `memAvailableKb` | {'int': 5957} |
| `memTotalKb` | {'int': 5957} |
| `otherPssKb` | {'int': 5957} |
| `processes` | {'int': 5957} |
| `pssFallbackProcesses` | {'int': 5957} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
