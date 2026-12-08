# sandbox_telemetry_parse — 2026-12-08 11:45:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2738494 lines=6063
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6051 |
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
| `chromeBrowserPssKb` | {'int': 6051} |
| `chromeGpuPssKb` | {'int': 6051} |
| `chromeOtherPssKb` | {'int': 6051} |
| `chromeProcesses` | {'int': 6051} |
| `chromeProfiles` | {'int': 6051} |
| `chromeRendererMaxPssKb` | {'int': 6051} |
| `chromeRendererPssKb` | {'int': 6051} |
| `chromeRenderers` | {'int': 6051} |
| `chromeTabs` | {'int': 6051} |
| `chromeTabsProbedProfiles` | {'int': 6051} |
| `chromeUtilityPssKb` | {'int': 6051} |
| `desktopPssKb` | {'int': 6051} |
| `hostPssKb` | {'int': 6051} |
| `kind` | {'str': 6051} |
| `memAvailableKb` | {'int': 6051} |
| `memTotalKb` | {'int': 6051} |
| `otherPssKb` | {'int': 6051} |
| `processes` | {'int': 6051} |
| `pssFallbackProcesses` | {'int': 6051} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
