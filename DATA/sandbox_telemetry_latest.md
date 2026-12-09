# sandbox_telemetry_parse — 2026-12-09 01:16:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3000145 lines=6643
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6629 |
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
| `chromeBrowserPssKb` | {'int': 6629} |
| `chromeGpuPssKb` | {'int': 6629} |
| `chromeOtherPssKb` | {'int': 6629} |
| `chromeProcesses` | {'int': 6629} |
| `chromeProfiles` | {'int': 6629} |
| `chromeRendererMaxPssKb` | {'int': 6629} |
| `chromeRendererPssKb` | {'int': 6629} |
| `chromeRenderers` | {'int': 6629} |
| `chromeTabs` | {'int': 6629} |
| `chromeTabsProbedProfiles` | {'int': 6629} |
| `chromeUtilityPssKb` | {'int': 6629} |
| `desktopPssKb` | {'int': 6629} |
| `hostPssKb` | {'int': 6629} |
| `kind` | {'str': 6629} |
| `memAvailableKb` | {'int': 6629} |
| `memTotalKb` | {'int': 6629} |
| `otherPssKb` | {'int': 6629} |
| `processes` | {'int': 6629} |
| `pssFallbackProcesses` | {'int': 6629} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
