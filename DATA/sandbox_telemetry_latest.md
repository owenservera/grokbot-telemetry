# sandbox_telemetry_parse — 2026-11-30 09:23:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1796043 lines=3976
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3968 |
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
| `chromeBrowserPssKb` | {'int': 3968} |
| `chromeGpuPssKb` | {'int': 3968} |
| `chromeOtherPssKb` | {'int': 3968} |
| `chromeProcesses` | {'int': 3968} |
| `chromeProfiles` | {'int': 3968} |
| `chromeRendererMaxPssKb` | {'int': 3968} |
| `chromeRendererPssKb` | {'int': 3968} |
| `chromeRenderers` | {'int': 3968} |
| `chromeTabs` | {'int': 3968} |
| `chromeTabsProbedProfiles` | {'int': 3968} |
| `chromeUtilityPssKb` | {'int': 3968} |
| `desktopPssKb` | {'int': 3968} |
| `hostPssKb` | {'int': 3968} |
| `kind` | {'str': 3968} |
| `memAvailableKb` | {'int': 3968} |
| `memTotalKb` | {'int': 3968} |
| `otherPssKb` | {'int': 3968} |
| `processes` | {'int': 3968} |
| `pssFallbackProcesses` | {'int': 3968} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
