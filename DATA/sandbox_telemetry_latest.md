# sandbox_telemetry_parse — 2026-12-10 03:28:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3519212 lines=7792
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7776 |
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
| `chromeBrowserPssKb` | {'int': 7776} |
| `chromeGpuPssKb` | {'int': 7776} |
| `chromeOtherPssKb` | {'int': 7776} |
| `chromeProcesses` | {'int': 7776} |
| `chromeProfiles` | {'int': 7776} |
| `chromeRendererMaxPssKb` | {'int': 7776} |
| `chromeRendererPssKb` | {'int': 7776} |
| `chromeRenderers` | {'int': 7776} |
| `chromeTabs` | {'int': 7776} |
| `chromeTabsProbedProfiles` | {'int': 7776} |
| `chromeUtilityPssKb` | {'int': 7776} |
| `desktopPssKb` | {'int': 7776} |
| `hostPssKb` | {'int': 7776} |
| `kind` | {'str': 7776} |
| `memAvailableKb` | {'int': 7776} |
| `memTotalKb` | {'int': 7776} |
| `otherPssKb` | {'int': 7776} |
| `processes` | {'int': 7776} |
| `pssFallbackProcesses` | {'int': 7776} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
