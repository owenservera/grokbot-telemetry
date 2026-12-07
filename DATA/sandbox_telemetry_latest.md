# sandbox_telemetry_parse — 2026-12-07 11:45:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2239155 lines=4960
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4948 |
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
| `chromeBrowserPssKb` | {'int': 4948} |
| `chromeGpuPssKb` | {'int': 4948} |
| `chromeOtherPssKb` | {'int': 4948} |
| `chromeProcesses` | {'int': 4948} |
| `chromeProfiles` | {'int': 4948} |
| `chromeRendererMaxPssKb` | {'int': 4948} |
| `chromeRendererPssKb` | {'int': 4948} |
| `chromeRenderers` | {'int': 4948} |
| `chromeTabs` | {'int': 4948} |
| `chromeTabsProbedProfiles` | {'int': 4948} |
| `chromeUtilityPssKb` | {'int': 4948} |
| `desktopPssKb` | {'int': 4948} |
| `hostPssKb` | {'int': 4948} |
| `kind` | {'str': 4948} |
| `memAvailableKb` | {'int': 4948} |
| `memTotalKb` | {'int': 4948} |
| `otherPssKb` | {'int': 4948} |
| `processes` | {'int': 4948} |
| `pssFallbackProcesses` | {'int': 4948} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
