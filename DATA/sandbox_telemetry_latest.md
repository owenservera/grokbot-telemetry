# sandbox_telemetry_parse — 2026-12-04 04:55:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=738504 lines=1641
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1631 |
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
| `chromeBrowserPssKb` | {'int': 1631} |
| `chromeGpuPssKb` | {'int': 1631} |
| `chromeOtherPssKb` | {'int': 1631} |
| `chromeProcesses` | {'int': 1631} |
| `chromeProfiles` | {'int': 1631} |
| `chromeRendererMaxPssKb` | {'int': 1631} |
| `chromeRendererPssKb` | {'int': 1631} |
| `chromeRenderers` | {'int': 1631} |
| `chromeTabs` | {'int': 1631} |
| `chromeTabsProbedProfiles` | {'int': 1631} |
| `chromeUtilityPssKb` | {'int': 1631} |
| `desktopPssKb` | {'int': 1631} |
| `hostPssKb` | {'int': 1631} |
| `kind` | {'str': 1631} |
| `memAvailableKb` | {'int': 1631} |
| `memTotalKb` | {'int': 1631} |
| `otherPssKb` | {'int': 1631} |
| `processes` | {'int': 1631} |
| `pssFallbackProcesses` | {'int': 1631} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
