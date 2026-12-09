# sandbox_telemetry_parse — 2026-12-09 02:29:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3025015 lines=6698
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6684 |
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
| `chromeBrowserPssKb` | {'int': 6684} |
| `chromeGpuPssKb` | {'int': 6684} |
| `chromeOtherPssKb` | {'int': 6684} |
| `chromeProcesses` | {'int': 6684} |
| `chromeProfiles` | {'int': 6684} |
| `chromeRendererMaxPssKb` | {'int': 6684} |
| `chromeRendererPssKb` | {'int': 6684} |
| `chromeRenderers` | {'int': 6684} |
| `chromeTabs` | {'int': 6684} |
| `chromeTabsProbedProfiles` | {'int': 6684} |
| `chromeUtilityPssKb` | {'int': 6684} |
| `desktopPssKb` | {'int': 6684} |
| `hostPssKb` | {'int': 6684} |
| `kind` | {'str': 6684} |
| `memAvailableKb` | {'int': 6684} |
| `memTotalKb` | {'int': 6684} |
| `otherPssKb` | {'int': 6684} |
| `processes` | {'int': 6684} |
| `pssFallbackProcesses` | {'int': 6684} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
