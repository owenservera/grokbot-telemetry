# sandbox_telemetry_parse — 2026-12-09 20:48:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3383961 lines=7493
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7477 |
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
| `chromeBrowserPssKb` | {'int': 7477} |
| `chromeGpuPssKb` | {'int': 7477} |
| `chromeOtherPssKb` | {'int': 7477} |
| `chromeProcesses` | {'int': 7477} |
| `chromeProfiles` | {'int': 7477} |
| `chromeRendererMaxPssKb` | {'int': 7477} |
| `chromeRendererPssKb` | {'int': 7477} |
| `chromeRenderers` | {'int': 7477} |
| `chromeTabs` | {'int': 7477} |
| `chromeTabsProbedProfiles` | {'int': 7477} |
| `chromeUtilityPssKb` | {'int': 7477} |
| `desktopPssKb` | {'int': 7477} |
| `hostPssKb` | {'int': 7477} |
| `kind` | {'str': 7477} |
| `memAvailableKb` | {'int': 7477} |
| `memTotalKb` | {'int': 7477} |
| `otherPssKb` | {'int': 7477} |
| `processes` | {'int': 7477} |
| `pssFallbackProcesses` | {'int': 7477} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
