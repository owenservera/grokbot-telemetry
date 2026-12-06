# sandbox_telemetry_parse — 2026-12-06 08:36:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1688276 lines=3743
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3731 |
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
| `chromeBrowserPssKb` | {'int': 3731} |
| `chromeGpuPssKb` | {'int': 3731} |
| `chromeOtherPssKb` | {'int': 3731} |
| `chromeProcesses` | {'int': 3731} |
| `chromeProfiles` | {'int': 3731} |
| `chromeRendererMaxPssKb` | {'int': 3731} |
| `chromeRendererPssKb` | {'int': 3731} |
| `chromeRenderers` | {'int': 3731} |
| `chromeTabs` | {'int': 3731} |
| `chromeTabsProbedProfiles` | {'int': 3731} |
| `chromeUtilityPssKb` | {'int': 3731} |
| `desktopPssKb` | {'int': 3731} |
| `hostPssKb` | {'int': 3731} |
| `kind` | {'str': 3731} |
| `memAvailableKb` | {'int': 3731} |
| `memTotalKb` | {'int': 3731} |
| `otherPssKb` | {'int': 3731} |
| `processes` | {'int': 3731} |
| `pssFallbackProcesses` | {'int': 3731} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
