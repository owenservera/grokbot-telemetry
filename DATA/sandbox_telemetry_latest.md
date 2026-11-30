# sandbox_telemetry_parse — 2026-12-01 00:38:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2092819 lines=4632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4624 |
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
| `chromeBrowserPssKb` | {'int': 4624} |
| `chromeGpuPssKb` | {'int': 4624} |
| `chromeOtherPssKb` | {'int': 4624} |
| `chromeProcesses` | {'int': 4624} |
| `chromeProfiles` | {'int': 4624} |
| `chromeRendererMaxPssKb` | {'int': 4624} |
| `chromeRendererPssKb` | {'int': 4624} |
| `chromeRenderers` | {'int': 4624} |
| `chromeTabs` | {'int': 4624} |
| `chromeTabsProbedProfiles` | {'int': 4624} |
| `chromeUtilityPssKb` | {'int': 4624} |
| `desktopPssKb` | {'int': 4624} |
| `hostPssKb` | {'int': 4624} |
| `kind` | {'str': 4624} |
| `memAvailableKb` | {'int': 4624} |
| `memTotalKb` | {'int': 4624} |
| `otherPssKb` | {'int': 4624} |
| `processes` | {'int': 4624} |
| `pssFallbackProcesses` | {'int': 4624} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
