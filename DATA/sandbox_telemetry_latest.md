# sandbox_telemetry_parse — 2026-12-06 05:02:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1630854 lines=3616
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3604 |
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
| `chromeBrowserPssKb` | {'int': 3604} |
| `chromeGpuPssKb` | {'int': 3604} |
| `chromeOtherPssKb` | {'int': 3604} |
| `chromeProcesses` | {'int': 3604} |
| `chromeProfiles` | {'int': 3604} |
| `chromeRendererMaxPssKb` | {'int': 3604} |
| `chromeRendererPssKb` | {'int': 3604} |
| `chromeRenderers` | {'int': 3604} |
| `chromeTabs` | {'int': 3604} |
| `chromeTabsProbedProfiles` | {'int': 3604} |
| `chromeUtilityPssKb` | {'int': 3604} |
| `desktopPssKb` | {'int': 3604} |
| `hostPssKb` | {'int': 3604} |
| `kind` | {'str': 3604} |
| `memAvailableKb` | {'int': 3604} |
| `memTotalKb` | {'int': 3604} |
| `otherPssKb` | {'int': 3604} |
| `processes` | {'int': 3604} |
| `pssFallbackProcesses` | {'int': 3604} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
