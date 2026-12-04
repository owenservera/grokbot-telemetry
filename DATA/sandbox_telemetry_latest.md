# sandbox_telemetry_parse — 2026-12-04 17:48:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=988724 lines=2196
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2184 |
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
| `chromeBrowserPssKb` | {'int': 2184} |
| `chromeGpuPssKb` | {'int': 2184} |
| `chromeOtherPssKb` | {'int': 2184} |
| `chromeProcesses` | {'int': 2184} |
| `chromeProfiles` | {'int': 2184} |
| `chromeRendererMaxPssKb` | {'int': 2184} |
| `chromeRendererPssKb` | {'int': 2184} |
| `chromeRenderers` | {'int': 2184} |
| `chromeTabs` | {'int': 2184} |
| `chromeTabsProbedProfiles` | {'int': 2184} |
| `chromeUtilityPssKb` | {'int': 2184} |
| `desktopPssKb` | {'int': 2184} |
| `hostPssKb` | {'int': 2184} |
| `kind` | {'str': 2184} |
| `memAvailableKb` | {'int': 2184} |
| `memTotalKb` | {'int': 2184} |
| `otherPssKb` | {'int': 2184} |
| `processes` | {'int': 2184} |
| `pssFallbackProcesses` | {'int': 2184} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
