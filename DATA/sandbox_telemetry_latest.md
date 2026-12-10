# sandbox_telemetry_parse — 2026-12-10 23:20:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3927338 lines=8695
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8677 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8677} |
| `chromeGpuPssKb` | {'int': 8677} |
| `chromeOtherPssKb` | {'int': 8677} |
| `chromeProcesses` | {'int': 8677} |
| `chromeProfiles` | {'int': 8677} |
| `chromeRendererMaxPssKb` | {'int': 8677} |
| `chromeRendererPssKb` | {'int': 8677} |
| `chromeRenderers` | {'int': 8677} |
| `chromeTabs` | {'int': 8677} |
| `chromeTabsProbedProfiles` | {'int': 8677} |
| `chromeUtilityPssKb` | {'int': 8677} |
| `desktopPssKb` | {'int': 8677} |
| `hostPssKb` | {'int': 8677} |
| `kind` | {'str': 8677} |
| `memAvailableKb` | {'int': 8677} |
| `memTotalKb` | {'int': 8677} |
| `otherPssKb` | {'int': 8677} |
| `processes` | {'int': 8677} |
| `pssFallbackProcesses` | {'int': 8677} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
