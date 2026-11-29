# sandbox_telemetry_parse — 2026-11-29 17:28:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1491089 lines=3302
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3294 |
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
| `chromeBrowserPssKb` | {'int': 3294} |
| `chromeGpuPssKb` | {'int': 3294} |
| `chromeOtherPssKb` | {'int': 3294} |
| `chromeProcesses` | {'int': 3294} |
| `chromeProfiles` | {'int': 3294} |
| `chromeRendererMaxPssKb` | {'int': 3294} |
| `chromeRendererPssKb` | {'int': 3294} |
| `chromeRenderers` | {'int': 3294} |
| `chromeTabs` | {'int': 3294} |
| `chromeTabsProbedProfiles` | {'int': 3294} |
| `chromeUtilityPssKb` | {'int': 3294} |
| `desktopPssKb` | {'int': 3294} |
| `hostPssKb` | {'int': 3294} |
| `kind` | {'str': 3294} |
| `memAvailableKb` | {'int': 3294} |
| `memTotalKb` | {'int': 3294} |
| `otherPssKb` | {'int': 3294} |
| `processes` | {'int': 3294} |
| `pssFallbackProcesses` | {'int': 3294} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
