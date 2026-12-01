# sandbox_telemetry_parse — 2026-12-01 05:40:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2186886 lines=4840
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4832 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4832} |
| `chromeGpuPssKb` | {'int': 4832} |
| `chromeOtherPssKb` | {'int': 4832} |
| `chromeProcesses` | {'int': 4832} |
| `chromeProfiles` | {'int': 4832} |
| `chromeRendererMaxPssKb` | {'int': 4832} |
| `chromeRendererPssKb` | {'int': 4832} |
| `chromeRenderers` | {'int': 4832} |
| `chromeTabs` | {'int': 4832} |
| `chromeTabsProbedProfiles` | {'int': 4832} |
| `chromeUtilityPssKb` | {'int': 4832} |
| `desktopPssKb` | {'int': 4832} |
| `hostPssKb` | {'int': 4832} |
| `kind` | {'str': 4832} |
| `memAvailableKb` | {'int': 4832} |
| `memTotalKb` | {'int': 4832} |
| `otherPssKb` | {'int': 4832} |
| `processes` | {'int': 4832} |
| `pssFallbackProcesses` | {'int': 4832} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
