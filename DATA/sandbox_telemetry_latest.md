# sandbox_telemetry_parse — 2026-12-10 15:08:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3760978 lines=8326
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8310 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8310} |
| `chromeGpuPssKb` | {'int': 8310} |
| `chromeOtherPssKb` | {'int': 8310} |
| `chromeProcesses` | {'int': 8310} |
| `chromeProfiles` | {'int': 8310} |
| `chromeRendererMaxPssKb` | {'int': 8310} |
| `chromeRendererPssKb` | {'int': 8310} |
| `chromeRenderers` | {'int': 8310} |
| `chromeTabs` | {'int': 8310} |
| `chromeTabsProbedProfiles` | {'int': 8310} |
| `chromeUtilityPssKb` | {'int': 8310} |
| `desktopPssKb` | {'int': 8310} |
| `hostPssKb` | {'int': 8310} |
| `kind` | {'str': 8310} |
| `memAvailableKb` | {'int': 8310} |
| `memTotalKb` | {'int': 8310} |
| `otherPssKb` | {'int': 8310} |
| `processes` | {'int': 8310} |
| `pssFallbackProcesses` | {'int': 8310} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
