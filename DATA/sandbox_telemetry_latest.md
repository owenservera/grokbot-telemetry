# sandbox_telemetry_parse — 2026-12-10 04:42:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3545438 lines=7850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7834 |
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
| `chromeBrowserPssKb` | {'int': 7834} |
| `chromeGpuPssKb` | {'int': 7834} |
| `chromeOtherPssKb` | {'int': 7834} |
| `chromeProcesses` | {'int': 7834} |
| `chromeProfiles` | {'int': 7834} |
| `chromeRendererMaxPssKb` | {'int': 7834} |
| `chromeRendererPssKb` | {'int': 7834} |
| `chromeRenderers` | {'int': 7834} |
| `chromeTabs` | {'int': 7834} |
| `chromeTabsProbedProfiles` | {'int': 7834} |
| `chromeUtilityPssKb` | {'int': 7834} |
| `desktopPssKb` | {'int': 7834} |
| `hostPssKb` | {'int': 7834} |
| `kind` | {'str': 7834} |
| `memAvailableKb` | {'int': 7834} |
| `memTotalKb` | {'int': 7834} |
| `otherPssKb` | {'int': 7834} |
| `processes` | {'int': 7834} |
| `pssFallbackProcesses` | {'int': 7834} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
