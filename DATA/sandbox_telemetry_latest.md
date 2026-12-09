# sandbox_telemetry_parse — 2026-12-09 20:26:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3378072 lines=7480
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7464 |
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
| `chromeBrowserPssKb` | {'int': 7464} |
| `chromeGpuPssKb` | {'int': 7464} |
| `chromeOtherPssKb` | {'int': 7464} |
| `chromeProcesses` | {'int': 7464} |
| `chromeProfiles` | {'int': 7464} |
| `chromeRendererMaxPssKb` | {'int': 7464} |
| `chromeRendererPssKb` | {'int': 7464} |
| `chromeRenderers` | {'int': 7464} |
| `chromeTabs` | {'int': 7464} |
| `chromeTabsProbedProfiles` | {'int': 7464} |
| `chromeUtilityPssKb` | {'int': 7464} |
| `desktopPssKb` | {'int': 7464} |
| `hostPssKb` | {'int': 7464} |
| `kind` | {'str': 7464} |
| `memAvailableKb` | {'int': 7464} |
| `memTotalKb` | {'int': 7464} |
| `otherPssKb` | {'int': 7464} |
| `processes` | {'int': 7464} |
| `pssFallbackProcesses` | {'int': 7464} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
