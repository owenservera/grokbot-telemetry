# sandbox_telemetry_parse — 2026-11-30 08:02:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1768447 lines=3915
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3907 |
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
| `chromeBrowserPssKb` | {'int': 3907} |
| `chromeGpuPssKb` | {'int': 3907} |
| `chromeOtherPssKb` | {'int': 3907} |
| `chromeProcesses` | {'int': 3907} |
| `chromeProfiles` | {'int': 3907} |
| `chromeRendererMaxPssKb` | {'int': 3907} |
| `chromeRendererPssKb` | {'int': 3907} |
| `chromeRenderers` | {'int': 3907} |
| `chromeTabs` | {'int': 3907} |
| `chromeTabsProbedProfiles` | {'int': 3907} |
| `chromeUtilityPssKb` | {'int': 3907} |
| `desktopPssKb` | {'int': 3907} |
| `hostPssKb` | {'int': 3907} |
| `kind` | {'str': 3907} |
| `memAvailableKb` | {'int': 3907} |
| `memTotalKb` | {'int': 3907} |
| `otherPssKb` | {'int': 3907} |
| `processes` | {'int': 3907} |
| `pssFallbackProcesses` | {'int': 3907} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
