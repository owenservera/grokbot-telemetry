# sandbox_telemetry_parse — 2026-11-29 01:54:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1159400 lines=2569
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2561 |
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
| `chromeBrowserPssKb` | {'int': 2561} |
| `chromeGpuPssKb` | {'int': 2561} |
| `chromeOtherPssKb` | {'int': 2561} |
| `chromeProcesses` | {'int': 2561} |
| `chromeProfiles` | {'int': 2561} |
| `chromeRendererMaxPssKb` | {'int': 2561} |
| `chromeRendererPssKb` | {'int': 2561} |
| `chromeRenderers` | {'int': 2561} |
| `chromeTabs` | {'int': 2561} |
| `chromeTabsProbedProfiles` | {'int': 2561} |
| `chromeUtilityPssKb` | {'int': 2561} |
| `desktopPssKb` | {'int': 2561} |
| `hostPssKb` | {'int': 2561} |
| `kind` | {'str': 2561} |
| `memAvailableKb` | {'int': 2561} |
| `memTotalKb` | {'int': 2561} |
| `otherPssKb` | {'int': 2561} |
| `processes` | {'int': 2561} |
| `pssFallbackProcesses` | {'int': 2561} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
