# sandbox_telemetry_parse — 2026-12-09 20:58:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3387585 lines=7501
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7485 |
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
| `chromeBrowserPssKb` | {'int': 7485} |
| `chromeGpuPssKb` | {'int': 7485} |
| `chromeOtherPssKb` | {'int': 7485} |
| `chromeProcesses` | {'int': 7485} |
| `chromeProfiles` | {'int': 7485} |
| `chromeRendererMaxPssKb` | {'int': 7485} |
| `chromeRendererPssKb` | {'int': 7485} |
| `chromeRenderers` | {'int': 7485} |
| `chromeTabs` | {'int': 7485} |
| `chromeTabsProbedProfiles` | {'int': 7485} |
| `chromeUtilityPssKb` | {'int': 7485} |
| `desktopPssKb` | {'int': 7485} |
| `hostPssKb` | {'int': 7485} |
| `kind` | {'str': 7485} |
| `memAvailableKb` | {'int': 7485} |
| `memTotalKb` | {'int': 7485} |
| `otherPssKb` | {'int': 7485} |
| `processes` | {'int': 7485} |
| `pssFallbackProcesses` | {'int': 7485} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
