# sandbox_telemetry_parse — 2026-11-30 08:50:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1785188 lines=3952
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3944 |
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
| `chromeBrowserPssKb` | {'int': 3944} |
| `chromeGpuPssKb` | {'int': 3944} |
| `chromeOtherPssKb` | {'int': 3944} |
| `chromeProcesses` | {'int': 3944} |
| `chromeProfiles` | {'int': 3944} |
| `chromeRendererMaxPssKb` | {'int': 3944} |
| `chromeRendererPssKb` | {'int': 3944} |
| `chromeRenderers` | {'int': 3944} |
| `chromeTabs` | {'int': 3944} |
| `chromeTabsProbedProfiles` | {'int': 3944} |
| `chromeUtilityPssKb` | {'int': 3944} |
| `desktopPssKb` | {'int': 3944} |
| `hostPssKb` | {'int': 3944} |
| `kind` | {'str': 3944} |
| `memAvailableKb` | {'int': 3944} |
| `memTotalKb` | {'int': 3944} |
| `otherPssKb` | {'int': 3944} |
| `processes` | {'int': 3944} |
| `pssFallbackProcesses` | {'int': 3944} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
