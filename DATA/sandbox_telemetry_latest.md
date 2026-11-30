# sandbox_telemetry_parse — 2026-11-30 20:05:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2010085 lines=4449
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4441 |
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
| `chromeBrowserPssKb` | {'int': 4441} |
| `chromeGpuPssKb` | {'int': 4441} |
| `chromeOtherPssKb` | {'int': 4441} |
| `chromeProcesses` | {'int': 4441} |
| `chromeProfiles` | {'int': 4441} |
| `chromeRendererMaxPssKb` | {'int': 4441} |
| `chromeRendererPssKb` | {'int': 4441} |
| `chromeRenderers` | {'int': 4441} |
| `chromeTabs` | {'int': 4441} |
| `chromeTabsProbedProfiles` | {'int': 4441} |
| `chromeUtilityPssKb` | {'int': 4441} |
| `desktopPssKb` | {'int': 4441} |
| `hostPssKb` | {'int': 4441} |
| `kind` | {'str': 4441} |
| `memAvailableKb` | {'int': 4441} |
| `memTotalKb` | {'int': 4441} |
| `otherPssKb` | {'int': 4441} |
| `processes` | {'int': 4441} |
| `pssFallbackProcesses` | {'int': 4441} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
