# sandbox_telemetry_parse — 2026-12-01 00:48:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2095988 lines=4639
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4631 |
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
| `chromeBrowserPssKb` | {'int': 4631} |
| `chromeGpuPssKb` | {'int': 4631} |
| `chromeOtherPssKb` | {'int': 4631} |
| `chromeProcesses` | {'int': 4631} |
| `chromeProfiles` | {'int': 4631} |
| `chromeRendererMaxPssKb` | {'int': 4631} |
| `chromeRendererPssKb` | {'int': 4631} |
| `chromeRenderers` | {'int': 4631} |
| `chromeTabs` | {'int': 4631} |
| `chromeTabsProbedProfiles` | {'int': 4631} |
| `chromeUtilityPssKb` | {'int': 4631} |
| `desktopPssKb` | {'int': 4631} |
| `hostPssKb` | {'int': 4631} |
| `kind` | {'str': 4631} |
| `memAvailableKb` | {'int': 4631} |
| `memTotalKb` | {'int': 4631} |
| `otherPssKb` | {'int': 4631} |
| `processes` | {'int': 4631} |
| `pssFallbackProcesses` | {'int': 4631} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
