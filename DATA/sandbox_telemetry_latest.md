# sandbox_telemetry_parse — 2026-12-03 13:22:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=436803 lines=974
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 964 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 964} |
| `chromeGpuPssKb` | {'int': 964} |
| `chromeOtherPssKb` | {'int': 964} |
| `chromeProcesses` | {'int': 964} |
| `chromeProfiles` | {'int': 964} |
| `chromeRendererMaxPssKb` | {'int': 964} |
| `chromeRendererPssKb` | {'int': 964} |
| `chromeRenderers` | {'int': 964} |
| `chromeTabs` | {'int': 964} |
| `chromeTabsProbedProfiles` | {'int': 964} |
| `chromeUtilityPssKb` | {'int': 964} |
| `desktopPssKb` | {'int': 964} |
| `hostPssKb` | {'int': 964} |
| `kind` | {'str': 964} |
| `memAvailableKb` | {'int': 964} |
| `memTotalKb` | {'int': 964} |
| `otherPssKb` | {'int': 964} |
| `processes` | {'int': 964} |
| `pssFallbackProcesses` | {'int': 964} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
