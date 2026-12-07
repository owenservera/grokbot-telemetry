# sandbox_telemetry_parse — 2026-12-07 11:26:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2231454 lines=4943
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4931 |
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
| `chromeBrowserPssKb` | {'int': 4931} |
| `chromeGpuPssKb` | {'int': 4931} |
| `chromeOtherPssKb` | {'int': 4931} |
| `chromeProcesses` | {'int': 4931} |
| `chromeProfiles` | {'int': 4931} |
| `chromeRendererMaxPssKb` | {'int': 4931} |
| `chromeRendererPssKb` | {'int': 4931} |
| `chromeRenderers` | {'int': 4931} |
| `chromeTabs` | {'int': 4931} |
| `chromeTabsProbedProfiles` | {'int': 4931} |
| `chromeUtilityPssKb` | {'int': 4931} |
| `desktopPssKb` | {'int': 4931} |
| `hostPssKb` | {'int': 4931} |
| `kind` | {'str': 4931} |
| `memAvailableKb` | {'int': 4931} |
| `memTotalKb` | {'int': 4931} |
| `otherPssKb` | {'int': 4931} |
| `processes` | {'int': 4931} |
| `pssFallbackProcesses` | {'int': 4931} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
