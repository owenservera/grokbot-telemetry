# sandbox_telemetry_parse — 2026-12-10 17:58:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3816374 lines=8450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8432 |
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
| `chromeBrowserPssKb` | {'int': 8432} |
| `chromeGpuPssKb` | {'int': 8432} |
| `chromeOtherPssKb` | {'int': 8432} |
| `chromeProcesses` | {'int': 8432} |
| `chromeProfiles` | {'int': 8432} |
| `chromeRendererMaxPssKb` | {'int': 8432} |
| `chromeRendererPssKb` | {'int': 8432} |
| `chromeRenderers` | {'int': 8432} |
| `chromeTabs` | {'int': 8432} |
| `chromeTabsProbedProfiles` | {'int': 8432} |
| `chromeUtilityPssKb` | {'int': 8432} |
| `desktopPssKb` | {'int': 8432} |
| `hostPssKb` | {'int': 8432} |
| `kind` | {'str': 8432} |
| `memAvailableKb` | {'int': 8432} |
| `memTotalKb` | {'int': 8432} |
| `otherPssKb` | {'int': 8432} |
| `processes` | {'int': 8432} |
| `pssFallbackProcesses` | {'int': 8432} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
