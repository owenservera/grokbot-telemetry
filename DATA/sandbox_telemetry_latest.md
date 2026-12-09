# sandbox_telemetry_parse — 2026-12-09 02:39:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3029536 lines=6708
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6694 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6694} |
| `chromeGpuPssKb` | {'int': 6694} |
| `chromeOtherPssKb` | {'int': 6694} |
| `chromeProcesses` | {'int': 6694} |
| `chromeProfiles` | {'int': 6694} |
| `chromeRendererMaxPssKb` | {'int': 6694} |
| `chromeRendererPssKb` | {'int': 6694} |
| `chromeRenderers` | {'int': 6694} |
| `chromeTabs` | {'int': 6694} |
| `chromeTabsProbedProfiles` | {'int': 6694} |
| `chromeUtilityPssKb` | {'int': 6694} |
| `desktopPssKb` | {'int': 6694} |
| `hostPssKb` | {'int': 6694} |
| `kind` | {'str': 6694} |
| `memAvailableKb` | {'int': 6694} |
| `memTotalKb` | {'int': 6694} |
| `otherPssKb` | {'int': 6694} |
| `processes` | {'int': 6694} |
| `pssFallbackProcesses` | {'int': 6694} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
