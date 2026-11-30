# sandbox_telemetry_parse — 2026-11-30 22:58:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2060721 lines=4561
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4553 |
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
| `chromeBrowserPssKb` | {'int': 4553} |
| `chromeGpuPssKb` | {'int': 4553} |
| `chromeOtherPssKb` | {'int': 4553} |
| `chromeProcesses` | {'int': 4553} |
| `chromeProfiles` | {'int': 4553} |
| `chromeRendererMaxPssKb` | {'int': 4553} |
| `chromeRendererPssKb` | {'int': 4553} |
| `chromeRenderers` | {'int': 4553} |
| `chromeTabs` | {'int': 4553} |
| `chromeTabsProbedProfiles` | {'int': 4553} |
| `chromeUtilityPssKb` | {'int': 4553} |
| `desktopPssKb` | {'int': 4553} |
| `hostPssKb` | {'int': 4553} |
| `kind` | {'str': 4553} |
| `memAvailableKb` | {'int': 4553} |
| `memTotalKb` | {'int': 4553} |
| `otherPssKb` | {'int': 4553} |
| `processes` | {'int': 4553} |
| `pssFallbackProcesses` | {'int': 4553} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
