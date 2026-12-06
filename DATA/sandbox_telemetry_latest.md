# sandbox_telemetry_parse — 2026-12-07 00:51:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2013169 lines=4461
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4449 |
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
| `chromeBrowserPssKb` | {'int': 4449} |
| `chromeGpuPssKb` | {'int': 4449} |
| `chromeOtherPssKb` | {'int': 4449} |
| `chromeProcesses` | {'int': 4449} |
| `chromeProfiles` | {'int': 4449} |
| `chromeRendererMaxPssKb` | {'int': 4449} |
| `chromeRendererPssKb` | {'int': 4449} |
| `chromeRenderers` | {'int': 4449} |
| `chromeTabs` | {'int': 4449} |
| `chromeTabsProbedProfiles` | {'int': 4449} |
| `chromeUtilityPssKb` | {'int': 4449} |
| `desktopPssKb` | {'int': 4449} |
| `hostPssKb` | {'int': 4449} |
| `kind` | {'str': 4449} |
| `memAvailableKb` | {'int': 4449} |
| `memTotalKb` | {'int': 4449} |
| `otherPssKb` | {'int': 4449} |
| `processes` | {'int': 4449} |
| `pssFallbackProcesses` | {'int': 4449} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
