# sandbox_telemetry_parse — 2026-11-30 12:23:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1850328 lines=4096
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4088 |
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
| `chromeBrowserPssKb` | {'int': 4088} |
| `chromeGpuPssKb` | {'int': 4088} |
| `chromeOtherPssKb` | {'int': 4088} |
| `chromeProcesses` | {'int': 4088} |
| `chromeProfiles` | {'int': 4088} |
| `chromeRendererMaxPssKb` | {'int': 4088} |
| `chromeRendererPssKb` | {'int': 4088} |
| `chromeRenderers` | {'int': 4088} |
| `chromeTabs` | {'int': 4088} |
| `chromeTabsProbedProfiles` | {'int': 4088} |
| `chromeUtilityPssKb` | {'int': 4088} |
| `desktopPssKb` | {'int': 4088} |
| `hostPssKb` | {'int': 4088} |
| `kind` | {'str': 4088} |
| `memAvailableKb` | {'int': 4088} |
| `memTotalKb` | {'int': 4088} |
| `otherPssKb` | {'int': 4088} |
| `processes` | {'int': 4088} |
| `pssFallbackProcesses` | {'int': 4088} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
