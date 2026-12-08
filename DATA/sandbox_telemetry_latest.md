# sandbox_telemetry_parse — 2026-12-08 14:44:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2794571 lines=6187
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6175 |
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
| `chromeBrowserPssKb` | {'int': 6175} |
| `chromeGpuPssKb` | {'int': 6175} |
| `chromeOtherPssKb` | {'int': 6175} |
| `chromeProcesses` | {'int': 6175} |
| `chromeProfiles` | {'int': 6175} |
| `chromeRendererMaxPssKb` | {'int': 6175} |
| `chromeRendererPssKb` | {'int': 6175} |
| `chromeRenderers` | {'int': 6175} |
| `chromeTabs` | {'int': 6175} |
| `chromeTabsProbedProfiles` | {'int': 6175} |
| `chromeUtilityPssKb` | {'int': 6175} |
| `desktopPssKb` | {'int': 6175} |
| `hostPssKb` | {'int': 6175} |
| `kind` | {'str': 6175} |
| `memAvailableKb` | {'int': 6175} |
| `memTotalKb` | {'int': 6175} |
| `otherPssKb` | {'int': 6175} |
| `processes` | {'int': 6175} |
| `pssFallbackProcesses` | {'int': 6175} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
