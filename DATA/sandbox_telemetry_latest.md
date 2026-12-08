# sandbox_telemetry_parse — 2026-12-09 00:34:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2985681 lines=6611
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6597 |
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
| `chromeBrowserPssKb` | {'int': 6597} |
| `chromeGpuPssKb` | {'int': 6597} |
| `chromeOtherPssKb` | {'int': 6597} |
| `chromeProcesses` | {'int': 6597} |
| `chromeProfiles` | {'int': 6597} |
| `chromeRendererMaxPssKb` | {'int': 6597} |
| `chromeRendererPssKb` | {'int': 6597} |
| `chromeRenderers` | {'int': 6597} |
| `chromeTabs` | {'int': 6597} |
| `chromeTabsProbedProfiles` | {'int': 6597} |
| `chromeUtilityPssKb` | {'int': 6597} |
| `desktopPssKb` | {'int': 6597} |
| `hostPssKb` | {'int': 6597} |
| `kind` | {'str': 6597} |
| `memAvailableKb` | {'int': 6597} |
| `memTotalKb` | {'int': 6597} |
| `otherPssKb` | {'int': 6597} |
| `processes` | {'int': 6597} |
| `pssFallbackProcesses` | {'int': 6597} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
