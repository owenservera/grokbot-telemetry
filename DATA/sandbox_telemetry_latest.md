# sandbox_telemetry_parse — 2026-12-01 23:29:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2516719 lines=5571
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5561 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5561} |
| `chromeGpuPssKb` | {'int': 5561} |
| `chromeOtherPssKb` | {'int': 5561} |
| `chromeProcesses` | {'int': 5561} |
| `chromeProfiles` | {'int': 5561} |
| `chromeRendererMaxPssKb` | {'int': 5561} |
| `chromeRendererPssKb` | {'int': 5561} |
| `chromeRenderers` | {'int': 5561} |
| `chromeTabs` | {'int': 5561} |
| `chromeTabsProbedProfiles` | {'int': 5561} |
| `chromeUtilityPssKb` | {'int': 5561} |
| `desktopPssKb` | {'int': 5561} |
| `hostPssKb` | {'int': 5561} |
| `kind` | {'str': 5561} |
| `memAvailableKb` | {'int': 5561} |
| `memTotalKb` | {'int': 5561} |
| `otherPssKb` | {'int': 5561} |
| `processes` | {'int': 5561} |
| `pssFallbackProcesses` | {'int': 5561} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
