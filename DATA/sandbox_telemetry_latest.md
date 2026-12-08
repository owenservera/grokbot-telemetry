# sandbox_telemetry_parse — 2026-12-08 01:29:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2517655 lines=5575
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5563 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5563} |
| `chromeGpuPssKb` | {'int': 5563} |
| `chromeOtherPssKb` | {'int': 5563} |
| `chromeProcesses` | {'int': 5563} |
| `chromeProfiles` | {'int': 5563} |
| `chromeRendererMaxPssKb` | {'int': 5563} |
| `chromeRendererPssKb` | {'int': 5563} |
| `chromeRenderers` | {'int': 5563} |
| `chromeTabs` | {'int': 5563} |
| `chromeTabsProbedProfiles` | {'int': 5563} |
| `chromeUtilityPssKb` | {'int': 5563} |
| `desktopPssKb` | {'int': 5563} |
| `hostPssKb` | {'int': 5563} |
| `kind` | {'str': 5563} |
| `memAvailableKb` | {'int': 5563} |
| `memTotalKb` | {'int': 5563} |
| `otherPssKb` | {'int': 5563} |
| `processes` | {'int': 5563} |
| `pssFallbackProcesses` | {'int': 5563} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
