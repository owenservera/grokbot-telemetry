# sandbox_telemetry_parse — 2026-12-10 00:16:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3451827 lines=7643
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7627 |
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
| `chromeBrowserPssKb` | {'int': 7627} |
| `chromeGpuPssKb` | {'int': 7627} |
| `chromeOtherPssKb` | {'int': 7627} |
| `chromeProcesses` | {'int': 7627} |
| `chromeProfiles` | {'int': 7627} |
| `chromeRendererMaxPssKb` | {'int': 7627} |
| `chromeRendererPssKb` | {'int': 7627} |
| `chromeRenderers` | {'int': 7627} |
| `chromeTabs` | {'int': 7627} |
| `chromeTabsProbedProfiles` | {'int': 7627} |
| `chromeUtilityPssKb` | {'int': 7627} |
| `desktopPssKb` | {'int': 7627} |
| `hostPssKb` | {'int': 7627} |
| `kind` | {'str': 7627} |
| `memAvailableKb` | {'int': 7627} |
| `memTotalKb` | {'int': 7627} |
| `otherPssKb` | {'int': 7627} |
| `processes` | {'int': 7627} |
| `pssFallbackProcesses` | {'int': 7627} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
