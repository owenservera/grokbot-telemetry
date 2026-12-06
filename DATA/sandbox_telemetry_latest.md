# sandbox_telemetry_parse — 2026-12-06 06:26:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1653906 lines=3667
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3655 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3655} |
| `chromeGpuPssKb` | {'int': 3655} |
| `chromeOtherPssKb` | {'int': 3655} |
| `chromeProcesses` | {'int': 3655} |
| `chromeProfiles` | {'int': 3655} |
| `chromeRendererMaxPssKb` | {'int': 3655} |
| `chromeRendererPssKb` | {'int': 3655} |
| `chromeRenderers` | {'int': 3655} |
| `chromeTabs` | {'int': 3655} |
| `chromeTabsProbedProfiles` | {'int': 3655} |
| `chromeUtilityPssKb` | {'int': 3655} |
| `desktopPssKb` | {'int': 3655} |
| `hostPssKb` | {'int': 3655} |
| `kind` | {'str': 3655} |
| `memAvailableKb` | {'int': 3655} |
| `memTotalKb` | {'int': 3655} |
| `otherPssKb` | {'int': 3655} |
| `processes` | {'int': 3655} |
| `pssFallbackProcesses` | {'int': 3655} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
