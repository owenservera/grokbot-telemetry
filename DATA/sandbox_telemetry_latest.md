# sandbox_telemetry_parse — 2026-12-09 10:26:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3179656 lines=7040
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7026 |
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
| `chromeBrowserPssKb` | {'int': 7026} |
| `chromeGpuPssKb` | {'int': 7026} |
| `chromeOtherPssKb` | {'int': 7026} |
| `chromeProcesses` | {'int': 7026} |
| `chromeProfiles` | {'int': 7026} |
| `chromeRendererMaxPssKb` | {'int': 7026} |
| `chromeRendererPssKb` | {'int': 7026} |
| `chromeRenderers` | {'int': 7026} |
| `chromeTabs` | {'int': 7026} |
| `chromeTabsProbedProfiles` | {'int': 7026} |
| `chromeUtilityPssKb` | {'int': 7026} |
| `desktopPssKb` | {'int': 7026} |
| `hostPssKb` | {'int': 7026} |
| `kind` | {'str': 7026} |
| `memAvailableKb` | {'int': 7026} |
| `memTotalKb` | {'int': 7026} |
| `otherPssKb` | {'int': 7026} |
| `processes` | {'int': 7026} |
| `pssFallbackProcesses` | {'int': 7026} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
