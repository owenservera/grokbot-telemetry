# sandbox_telemetry_parse — 2026-12-10 18:56:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3837209 lines=8496
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8478 |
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
| `chromeBrowserPssKb` | {'int': 8478} |
| `chromeGpuPssKb` | {'int': 8478} |
| `chromeOtherPssKb` | {'int': 8478} |
| `chromeProcesses` | {'int': 8478} |
| `chromeProfiles` | {'int': 8478} |
| `chromeRendererMaxPssKb` | {'int': 8478} |
| `chromeRendererPssKb` | {'int': 8478} |
| `chromeRenderers` | {'int': 8478} |
| `chromeTabs` | {'int': 8478} |
| `chromeTabsProbedProfiles` | {'int': 8478} |
| `chromeUtilityPssKb` | {'int': 8478} |
| `desktopPssKb` | {'int': 8478} |
| `hostPssKb` | {'int': 8478} |
| `kind` | {'str': 8478} |
| `memAvailableKb` | {'int': 8478} |
| `memTotalKb` | {'int': 8478} |
| `otherPssKb` | {'int': 8478} |
| `processes` | {'int': 8478} |
| `pssFallbackProcesses` | {'int': 8478} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
