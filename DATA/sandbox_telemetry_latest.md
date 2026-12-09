# sandbox_telemetry_parse — 2026-12-09 05:02:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3074298 lines=6807
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6793 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6793} |
| `chromeGpuPssKb` | {'int': 6793} |
| `chromeOtherPssKb` | {'int': 6793} |
| `chromeProcesses` | {'int': 6793} |
| `chromeProfiles` | {'int': 6793} |
| `chromeRendererMaxPssKb` | {'int': 6793} |
| `chromeRendererPssKb` | {'int': 6793} |
| `chromeRenderers` | {'int': 6793} |
| `chromeTabs` | {'int': 6793} |
| `chromeTabsProbedProfiles` | {'int': 6793} |
| `chromeUtilityPssKb` | {'int': 6793} |
| `desktopPssKb` | {'int': 6793} |
| `hostPssKb` | {'int': 6793} |
| `kind` | {'str': 6793} |
| `memAvailableKb` | {'int': 6793} |
| `memTotalKb` | {'int': 6793} |
| `otherPssKb` | {'int': 6793} |
| `processes` | {'int': 6793} |
| `pssFallbackProcesses` | {'int': 6793} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
