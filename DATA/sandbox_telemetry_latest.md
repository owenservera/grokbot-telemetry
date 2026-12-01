# sandbox_telemetry_parse — 2026-12-01 21:20:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2473746 lines=5476
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5466 |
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
| `chromeBrowserPssKb` | {'int': 5466} |
| `chromeGpuPssKb` | {'int': 5466} |
| `chromeOtherPssKb` | {'int': 5466} |
| `chromeProcesses` | {'int': 5466} |
| `chromeProfiles` | {'int': 5466} |
| `chromeRendererMaxPssKb` | {'int': 5466} |
| `chromeRendererPssKb` | {'int': 5466} |
| `chromeRenderers` | {'int': 5466} |
| `chromeTabs` | {'int': 5466} |
| `chromeTabsProbedProfiles` | {'int': 5466} |
| `chromeUtilityPssKb` | {'int': 5466} |
| `desktopPssKb` | {'int': 5466} |
| `hostPssKb` | {'int': 5466} |
| `kind` | {'str': 5466} |
| `memAvailableKb` | {'int': 5466} |
| `memTotalKb` | {'int': 5466} |
| `otherPssKb` | {'int': 5466} |
| `processes` | {'int': 5466} |
| `pssFallbackProcesses` | {'int': 5466} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
