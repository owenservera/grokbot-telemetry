# sandbox_telemetry_parse — 2026-12-06 21:30:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1948909 lines=4319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4307 |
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
| `chromeBrowserPssKb` | {'int': 4307} |
| `chromeGpuPssKb` | {'int': 4307} |
| `chromeOtherPssKb` | {'int': 4307} |
| `chromeProcesses` | {'int': 4307} |
| `chromeProfiles` | {'int': 4307} |
| `chromeRendererMaxPssKb` | {'int': 4307} |
| `chromeRendererPssKb` | {'int': 4307} |
| `chromeRenderers` | {'int': 4307} |
| `chromeTabs` | {'int': 4307} |
| `chromeTabsProbedProfiles` | {'int': 4307} |
| `chromeUtilityPssKb` | {'int': 4307} |
| `desktopPssKb` | {'int': 4307} |
| `hostPssKb` | {'int': 4307} |
| `kind` | {'str': 4307} |
| `memAvailableKb` | {'int': 4307} |
| `memTotalKb` | {'int': 4307} |
| `otherPssKb` | {'int': 4307} |
| `processes` | {'int': 4307} |
| `pssFallbackProcesses` | {'int': 4307} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
