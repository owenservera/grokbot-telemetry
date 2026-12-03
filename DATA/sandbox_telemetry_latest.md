# sandbox_telemetry_parse — 2026-12-03 03:26:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=248235 lines=557
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 547 |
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
| `chromeBrowserPssKb` | {'int': 547} |
| `chromeGpuPssKb` | {'int': 547} |
| `chromeOtherPssKb` | {'int': 547} |
| `chromeProcesses` | {'int': 547} |
| `chromeProfiles` | {'int': 547} |
| `chromeRendererMaxPssKb` | {'int': 547} |
| `chromeRendererPssKb` | {'int': 547} |
| `chromeRenderers` | {'int': 547} |
| `chromeTabs` | {'int': 547} |
| `chromeTabsProbedProfiles` | {'int': 547} |
| `chromeUtilityPssKb` | {'int': 547} |
| `desktopPssKb` | {'int': 547} |
| `hostPssKb` | {'int': 547} |
| `kind` | {'str': 547} |
| `memAvailableKb` | {'int': 547} |
| `memTotalKb` | {'int': 547} |
| `otherPssKb` | {'int': 547} |
| `processes` | {'int': 547} |
| `pssFallbackProcesses` | {'int': 547} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
