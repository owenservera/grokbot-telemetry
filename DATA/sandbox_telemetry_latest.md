# sandbox_telemetry_parse — 2026-12-08 17:02:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2842254 lines=6294
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6280 |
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
| `chromeBrowserPssKb` | {'int': 6280} |
| `chromeGpuPssKb` | {'int': 6280} |
| `chromeOtherPssKb` | {'int': 6280} |
| `chromeProcesses` | {'int': 6280} |
| `chromeProfiles` | {'int': 6280} |
| `chromeRendererMaxPssKb` | {'int': 6280} |
| `chromeRendererPssKb` | {'int': 6280} |
| `chromeRenderers` | {'int': 6280} |
| `chromeTabs` | {'int': 6280} |
| `chromeTabsProbedProfiles` | {'int': 6280} |
| `chromeUtilityPssKb` | {'int': 6280} |
| `desktopPssKb` | {'int': 6280} |
| `hostPssKb` | {'int': 6280} |
| `kind` | {'str': 6280} |
| `memAvailableKb` | {'int': 6280} |
| `memTotalKb` | {'int': 6280} |
| `otherPssKb` | {'int': 6280} |
| `processes` | {'int': 6280} |
| `pssFallbackProcesses` | {'int': 6280} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
