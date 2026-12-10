# sandbox_telemetry_parse — 2026-12-10 02:15:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3491168 lines=7730
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7714 |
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
| `chromeBrowserPssKb` | {'int': 7714} |
| `chromeGpuPssKb` | {'int': 7714} |
| `chromeOtherPssKb` | {'int': 7714} |
| `chromeProcesses` | {'int': 7714} |
| `chromeProfiles` | {'int': 7714} |
| `chromeRendererMaxPssKb` | {'int': 7714} |
| `chromeRendererPssKb` | {'int': 7714} |
| `chromeRenderers` | {'int': 7714} |
| `chromeTabs` | {'int': 7714} |
| `chromeTabsProbedProfiles` | {'int': 7714} |
| `chromeUtilityPssKb` | {'int': 7714} |
| `desktopPssKb` | {'int': 7714} |
| `hostPssKb` | {'int': 7714} |
| `kind` | {'str': 7714} |
| `memAvailableKb` | {'int': 7714} |
| `memTotalKb` | {'int': 7714} |
| `otherPssKb` | {'int': 7714} |
| `processes` | {'int': 7714} |
| `pssFallbackProcesses` | {'int': 7714} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
