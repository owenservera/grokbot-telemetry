# sandbox_telemetry_parse — 2026-11-30 15:01:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1906484 lines=4220
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4212 |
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
| `chromeBrowserPssKb` | {'int': 4212} |
| `chromeGpuPssKb` | {'int': 4212} |
| `chromeOtherPssKb` | {'int': 4212} |
| `chromeProcesses` | {'int': 4212} |
| `chromeProfiles` | {'int': 4212} |
| `chromeRendererMaxPssKb` | {'int': 4212} |
| `chromeRendererPssKb` | {'int': 4212} |
| `chromeRenderers` | {'int': 4212} |
| `chromeTabs` | {'int': 4212} |
| `chromeTabsProbedProfiles` | {'int': 4212} |
| `chromeUtilityPssKb` | {'int': 4212} |
| `desktopPssKb` | {'int': 4212} |
| `hostPssKb` | {'int': 4212} |
| `kind` | {'str': 4212} |
| `memAvailableKb` | {'int': 4212} |
| `memTotalKb` | {'int': 4212} |
| `otherPssKb` | {'int': 4212} |
| `processes` | {'int': 4212} |
| `pssFallbackProcesses` | {'int': 4212} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
