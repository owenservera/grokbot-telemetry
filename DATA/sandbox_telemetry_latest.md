# sandbox_telemetry_parse — 2026-12-05 00:39:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1116240 lines=2478
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2466 |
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
| `chromeBrowserPssKb` | {'int': 2466} |
| `chromeGpuPssKb` | {'int': 2466} |
| `chromeOtherPssKb` | {'int': 2466} |
| `chromeProcesses` | {'int': 2466} |
| `chromeProfiles` | {'int': 2466} |
| `chromeRendererMaxPssKb` | {'int': 2466} |
| `chromeRendererPssKb` | {'int': 2466} |
| `chromeRenderers` | {'int': 2466} |
| `chromeTabs` | {'int': 2466} |
| `chromeTabsProbedProfiles` | {'int': 2466} |
| `chromeUtilityPssKb` | {'int': 2466} |
| `desktopPssKb` | {'int': 2466} |
| `hostPssKb` | {'int': 2466} |
| `kind` | {'str': 2466} |
| `memAvailableKb` | {'int': 2466} |
| `memTotalKb` | {'int': 2466} |
| `otherPssKb` | {'int': 2466} |
| `processes` | {'int': 2466} |
| `pssFallbackProcesses` | {'int': 2466} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
