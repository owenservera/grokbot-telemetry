# sandbox_telemetry_parse — 2026-12-01 03:57:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2157044 lines=4774
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4766 |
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
| `chromeBrowserPssKb` | {'int': 4766} |
| `chromeGpuPssKb` | {'int': 4766} |
| `chromeOtherPssKb` | {'int': 4766} |
| `chromeProcesses` | {'int': 4766} |
| `chromeProfiles` | {'int': 4766} |
| `chromeRendererMaxPssKb` | {'int': 4766} |
| `chromeRendererPssKb` | {'int': 4766} |
| `chromeRenderers` | {'int': 4766} |
| `chromeTabs` | {'int': 4766} |
| `chromeTabsProbedProfiles` | {'int': 4766} |
| `chromeUtilityPssKb` | {'int': 4766} |
| `desktopPssKb` | {'int': 4766} |
| `hostPssKb` | {'int': 4766} |
| `kind` | {'str': 4766} |
| `memAvailableKb` | {'int': 4766} |
| `memTotalKb` | {'int': 4766} |
| `otherPssKb` | {'int': 4766} |
| `processes` | {'int': 4766} |
| `pssFallbackProcesses` | {'int': 4766} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
