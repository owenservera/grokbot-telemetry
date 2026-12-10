# sandbox_telemetry_parse — 2026-12-11 00:31:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3951796 lines=8749
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8731 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8731} |
| `chromeGpuPssKb` | {'int': 8731} |
| `chromeOtherPssKb` | {'int': 8731} |
| `chromeProcesses` | {'int': 8731} |
| `chromeProfiles` | {'int': 8731} |
| `chromeRendererMaxPssKb` | {'int': 8731} |
| `chromeRendererPssKb` | {'int': 8731} |
| `chromeRenderers` | {'int': 8731} |
| `chromeTabs` | {'int': 8731} |
| `chromeTabsProbedProfiles` | {'int': 8731} |
| `chromeUtilityPssKb` | {'int': 8731} |
| `desktopPssKb` | {'int': 8731} |
| `hostPssKb` | {'int': 8731} |
| `kind` | {'str': 8731} |
| `memAvailableKb` | {'int': 8731} |
| `memTotalKb` | {'int': 8731} |
| `otherPssKb` | {'int': 8731} |
| `processes` | {'int': 8731} |
| `pssFallbackProcesses` | {'int': 8731} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
