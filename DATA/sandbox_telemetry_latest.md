# sandbox_telemetry_parse — 2026-12-10 11:20:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3683527 lines=8155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8139 |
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
| `chromeBrowserPssKb` | {'int': 8139} |
| `chromeGpuPssKb` | {'int': 8139} |
| `chromeOtherPssKb` | {'int': 8139} |
| `chromeProcesses` | {'int': 8139} |
| `chromeProfiles` | {'int': 8139} |
| `chromeRendererMaxPssKb` | {'int': 8139} |
| `chromeRendererPssKb` | {'int': 8139} |
| `chromeRenderers` | {'int': 8139} |
| `chromeTabs` | {'int': 8139} |
| `chromeTabsProbedProfiles` | {'int': 8139} |
| `chromeUtilityPssKb` | {'int': 8139} |
| `desktopPssKb` | {'int': 8139} |
| `hostPssKb` | {'int': 8139} |
| `kind` | {'str': 8139} |
| `memAvailableKb` | {'int': 8139} |
| `memTotalKb` | {'int': 8139} |
| `otherPssKb` | {'int': 8139} |
| `processes` | {'int': 8139} |
| `pssFallbackProcesses` | {'int': 8139} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
