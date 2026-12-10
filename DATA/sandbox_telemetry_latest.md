# sandbox_telemetry_parse — 2026-12-10 03:44:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3525543 lines=7806
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7790 |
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
| `chromeBrowserPssKb` | {'int': 7790} |
| `chromeGpuPssKb` | {'int': 7790} |
| `chromeOtherPssKb` | {'int': 7790} |
| `chromeProcesses` | {'int': 7790} |
| `chromeProfiles` | {'int': 7790} |
| `chromeRendererMaxPssKb` | {'int': 7790} |
| `chromeRendererPssKb` | {'int': 7790} |
| `chromeRenderers` | {'int': 7790} |
| `chromeTabs` | {'int': 7790} |
| `chromeTabsProbedProfiles` | {'int': 7790} |
| `chromeUtilityPssKb` | {'int': 7790} |
| `desktopPssKb` | {'int': 7790} |
| `hostPssKb` | {'int': 7790} |
| `kind` | {'str': 7790} |
| `memAvailableKb` | {'int': 7790} |
| `memTotalKb` | {'int': 7790} |
| `otherPssKb` | {'int': 7790} |
| `processes` | {'int': 7790} |
| `pssFallbackProcesses` | {'int': 7790} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
