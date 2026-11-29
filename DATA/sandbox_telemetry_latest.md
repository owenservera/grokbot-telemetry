# sandbox_telemetry_parse — 2026-11-29 04:45:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1219585 lines=2702
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2694 |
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
| `chromeBrowserPssKb` | {'int': 2694} |
| `chromeGpuPssKb` | {'int': 2694} |
| `chromeOtherPssKb` | {'int': 2694} |
| `chromeProcesses` | {'int': 2694} |
| `chromeProfiles` | {'int': 2694} |
| `chromeRendererMaxPssKb` | {'int': 2694} |
| `chromeRendererPssKb` | {'int': 2694} |
| `chromeRenderers` | {'int': 2694} |
| `chromeTabs` | {'int': 2694} |
| `chromeTabsProbedProfiles` | {'int': 2694} |
| `chromeUtilityPssKb` | {'int': 2694} |
| `desktopPssKb` | {'int': 2694} |
| `hostPssKb` | {'int': 2694} |
| `kind` | {'str': 2694} |
| `memAvailableKb` | {'int': 2694} |
| `memTotalKb` | {'int': 2694} |
| `otherPssKb` | {'int': 2694} |
| `processes` | {'int': 2694} |
| `pssFallbackProcesses` | {'int': 2694} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
