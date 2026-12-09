# sandbox_telemetry_parse — 2026-12-09 22:19:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3413378 lines=7558
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7542 |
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
| `chromeBrowserPssKb` | {'int': 7542} |
| `chromeGpuPssKb` | {'int': 7542} |
| `chromeOtherPssKb` | {'int': 7542} |
| `chromeProcesses` | {'int': 7542} |
| `chromeProfiles` | {'int': 7542} |
| `chromeRendererMaxPssKb` | {'int': 7542} |
| `chromeRendererPssKb` | {'int': 7542} |
| `chromeRenderers` | {'int': 7542} |
| `chromeTabs` | {'int': 7542} |
| `chromeTabsProbedProfiles` | {'int': 7542} |
| `chromeUtilityPssKb` | {'int': 7542} |
| `desktopPssKb` | {'int': 7542} |
| `hostPssKb` | {'int': 7542} |
| `kind` | {'str': 7542} |
| `memAvailableKb` | {'int': 7542} |
| `memTotalKb` | {'int': 7542} |
| `otherPssKb` | {'int': 7542} |
| `processes` | {'int': 7542} |
| `pssFallbackProcesses` | {'int': 7542} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
