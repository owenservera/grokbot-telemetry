# sandbox_telemetry_parse — 2026-11-30 20:33:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2021385 lines=4474
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4466 |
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
| `chromeBrowserPssKb` | {'int': 4466} |
| `chromeGpuPssKb` | {'int': 4466} |
| `chromeOtherPssKb` | {'int': 4466} |
| `chromeProcesses` | {'int': 4466} |
| `chromeProfiles` | {'int': 4466} |
| `chromeRendererMaxPssKb` | {'int': 4466} |
| `chromeRendererPssKb` | {'int': 4466} |
| `chromeRenderers` | {'int': 4466} |
| `chromeTabs` | {'int': 4466} |
| `chromeTabsProbedProfiles` | {'int': 4466} |
| `chromeUtilityPssKb` | {'int': 4466} |
| `desktopPssKb` | {'int': 4466} |
| `hostPssKb` | {'int': 4466} |
| `kind` | {'str': 4466} |
| `memAvailableKb` | {'int': 4466} |
| `memTotalKb` | {'int': 4466} |
| `otherPssKb` | {'int': 4466} |
| `processes` | {'int': 4466} |
| `pssFallbackProcesses` | {'int': 4466} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
