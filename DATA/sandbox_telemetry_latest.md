# sandbox_telemetry_parse — 2026-12-09 00:17:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2979805 lines=6598
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6584 |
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
| `chromeBrowserPssKb` | {'int': 6584} |
| `chromeGpuPssKb` | {'int': 6584} |
| `chromeOtherPssKb` | {'int': 6584} |
| `chromeProcesses` | {'int': 6584} |
| `chromeProfiles` | {'int': 6584} |
| `chromeRendererMaxPssKb` | {'int': 6584} |
| `chromeRendererPssKb` | {'int': 6584} |
| `chromeRenderers` | {'int': 6584} |
| `chromeTabs` | {'int': 6584} |
| `chromeTabsProbedProfiles` | {'int': 6584} |
| `chromeUtilityPssKb` | {'int': 6584} |
| `desktopPssKb` | {'int': 6584} |
| `hostPssKb` | {'int': 6584} |
| `kind` | {'str': 6584} |
| `memAvailableKb` | {'int': 6584} |
| `memTotalKb` | {'int': 6584} |
| `otherPssKb` | {'int': 6584} |
| `processes` | {'int': 6584} |
| `pssFallbackProcesses` | {'int': 6584} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
