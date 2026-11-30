# sandbox_telemetry_parse — 2026-11-30 13:19:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1870244 lines=4140
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4132 |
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
| `chromeBrowserPssKb` | {'int': 4132} |
| `chromeGpuPssKb` | {'int': 4132} |
| `chromeOtherPssKb` | {'int': 4132} |
| `chromeProcesses` | {'int': 4132} |
| `chromeProfiles` | {'int': 4132} |
| `chromeRendererMaxPssKb` | {'int': 4132} |
| `chromeRendererPssKb` | {'int': 4132} |
| `chromeRenderers` | {'int': 4132} |
| `chromeTabs` | {'int': 4132} |
| `chromeTabsProbedProfiles` | {'int': 4132} |
| `chromeUtilityPssKb` | {'int': 4132} |
| `desktopPssKb` | {'int': 4132} |
| `hostPssKb` | {'int': 4132} |
| `kind` | {'str': 4132} |
| `memAvailableKb` | {'int': 4132} |
| `memTotalKb` | {'int': 4132} |
| `otherPssKb` | {'int': 4132} |
| `processes` | {'int': 4132} |
| `pssFallbackProcesses` | {'int': 4132} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
