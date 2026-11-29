# sandbox_telemetry_parse — 2026-11-29 23:08:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1600636 lines=3544
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3536 |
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
| `chromeBrowserPssKb` | {'int': 3536} |
| `chromeGpuPssKb` | {'int': 3536} |
| `chromeOtherPssKb` | {'int': 3536} |
| `chromeProcesses` | {'int': 3536} |
| `chromeProfiles` | {'int': 3536} |
| `chromeRendererMaxPssKb` | {'int': 3536} |
| `chromeRendererPssKb` | {'int': 3536} |
| `chromeRenderers` | {'int': 3536} |
| `chromeTabs` | {'int': 3536} |
| `chromeTabsProbedProfiles` | {'int': 3536} |
| `chromeUtilityPssKb` | {'int': 3536} |
| `desktopPssKb` | {'int': 3536} |
| `hostPssKb` | {'int': 3536} |
| `kind` | {'str': 3536} |
| `memAvailableKb` | {'int': 3536} |
| `memTotalKb` | {'int': 3536} |
| `otherPssKb` | {'int': 3536} |
| `processes` | {'int': 3536} |
| `pssFallbackProcesses` | {'int': 3536} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
