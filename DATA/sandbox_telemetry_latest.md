# sandbox_telemetry_parse — 2026-12-10 20:12:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3864382 lines=8556
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8538 |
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
| `chromeBrowserPssKb` | {'int': 8538} |
| `chromeGpuPssKb` | {'int': 8538} |
| `chromeOtherPssKb` | {'int': 8538} |
| `chromeProcesses` | {'int': 8538} |
| `chromeProfiles` | {'int': 8538} |
| `chromeRendererMaxPssKb` | {'int': 8538} |
| `chromeRendererPssKb` | {'int': 8538} |
| `chromeRenderers` | {'int': 8538} |
| `chromeTabs` | {'int': 8538} |
| `chromeTabsProbedProfiles` | {'int': 8538} |
| `chromeUtilityPssKb` | {'int': 8538} |
| `desktopPssKb` | {'int': 8538} |
| `hostPssKb` | {'int': 8538} |
| `kind` | {'str': 8538} |
| `memAvailableKb` | {'int': 8538} |
| `memTotalKb` | {'int': 8538} |
| `otherPssKb` | {'int': 8538} |
| `processes` | {'int': 8538} |
| `pssFallbackProcesses` | {'int': 8538} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
