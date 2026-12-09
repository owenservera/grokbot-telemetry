# sandbox_telemetry_parse — 2026-12-09 10:51:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3187341 lines=7057
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7043 |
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
| `chromeBrowserPssKb` | {'int': 7043} |
| `chromeGpuPssKb` | {'int': 7043} |
| `chromeOtherPssKb` | {'int': 7043} |
| `chromeProcesses` | {'int': 7043} |
| `chromeProfiles` | {'int': 7043} |
| `chromeRendererMaxPssKb` | {'int': 7043} |
| `chromeRendererPssKb` | {'int': 7043} |
| `chromeRenderers` | {'int': 7043} |
| `chromeTabs` | {'int': 7043} |
| `chromeTabsProbedProfiles` | {'int': 7043} |
| `chromeUtilityPssKb` | {'int': 7043} |
| `desktopPssKb` | {'int': 7043} |
| `hostPssKb` | {'int': 7043} |
| `kind` | {'str': 7043} |
| `memAvailableKb` | {'int': 7043} |
| `memTotalKb` | {'int': 7043} |
| `otherPssKb` | {'int': 7043} |
| `processes` | {'int': 7043} |
| `pssFallbackProcesses` | {'int': 7043} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
