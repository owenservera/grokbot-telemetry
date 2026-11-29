# sandbox_telemetry_parse — 2026-11-29 18:59:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1518713 lines=3363
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3355 |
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
| `chromeBrowserPssKb` | {'int': 3355} |
| `chromeGpuPssKb` | {'int': 3355} |
| `chromeOtherPssKb` | {'int': 3355} |
| `chromeProcesses` | {'int': 3355} |
| `chromeProfiles` | {'int': 3355} |
| `chromeRendererMaxPssKb` | {'int': 3355} |
| `chromeRendererPssKb` | {'int': 3355} |
| `chromeRenderers` | {'int': 3355} |
| `chromeTabs` | {'int': 3355} |
| `chromeTabsProbedProfiles` | {'int': 3355} |
| `chromeUtilityPssKb` | {'int': 3355} |
| `desktopPssKb` | {'int': 3355} |
| `hostPssKb` | {'int': 3355} |
| `kind` | {'str': 3355} |
| `memAvailableKb` | {'int': 3355} |
| `memTotalKb` | {'int': 3355} |
| `otherPssKb` | {'int': 3355} |
| `processes` | {'int': 3355} |
| `pssFallbackProcesses` | {'int': 3355} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
