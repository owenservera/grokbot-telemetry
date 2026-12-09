# sandbox_telemetry_parse — 2026-12-09 22:38:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3420164 lines=7573
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7557 |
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
| `chromeBrowserPssKb` | {'int': 7557} |
| `chromeGpuPssKb` | {'int': 7557} |
| `chromeOtherPssKb` | {'int': 7557} |
| `chromeProcesses` | {'int': 7557} |
| `chromeProfiles` | {'int': 7557} |
| `chromeRendererMaxPssKb` | {'int': 7557} |
| `chromeRendererPssKb` | {'int': 7557} |
| `chromeRenderers` | {'int': 7557} |
| `chromeTabs` | {'int': 7557} |
| `chromeTabsProbedProfiles` | {'int': 7557} |
| `chromeUtilityPssKb` | {'int': 7557} |
| `desktopPssKb` | {'int': 7557} |
| `hostPssKb` | {'int': 7557} |
| `kind` | {'str': 7557} |
| `memAvailableKb` | {'int': 7557} |
| `memTotalKb` | {'int': 7557} |
| `otherPssKb` | {'int': 7557} |
| `processes` | {'int': 7557} |
| `pssFallbackProcesses` | {'int': 7557} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
