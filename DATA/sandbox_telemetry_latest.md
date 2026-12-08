# sandbox_telemetry_parse — 2026-12-08 06:54:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2638062 lines=5841
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5829 |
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
| `chromeBrowserPssKb` | {'int': 5829} |
| `chromeGpuPssKb` | {'int': 5829} |
| `chromeOtherPssKb` | {'int': 5829} |
| `chromeProcesses` | {'int': 5829} |
| `chromeProfiles` | {'int': 5829} |
| `chromeRendererMaxPssKb` | {'int': 5829} |
| `chromeRendererPssKb` | {'int': 5829} |
| `chromeRenderers` | {'int': 5829} |
| `chromeTabs` | {'int': 5829} |
| `chromeTabsProbedProfiles` | {'int': 5829} |
| `chromeUtilityPssKb` | {'int': 5829} |
| `desktopPssKb` | {'int': 5829} |
| `hostPssKb` | {'int': 5829} |
| `kind` | {'str': 5829} |
| `memAvailableKb` | {'int': 5829} |
| `memTotalKb` | {'int': 5829} |
| `otherPssKb` | {'int': 5829} |
| `processes` | {'int': 5829} |
| `pssFallbackProcesses` | {'int': 5829} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
