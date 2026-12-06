# sandbox_telemetry_parse — 2026-12-06 23:42:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1992344 lines=4415
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4403 |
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
| `chromeBrowserPssKb` | {'int': 4403} |
| `chromeGpuPssKb` | {'int': 4403} |
| `chromeOtherPssKb` | {'int': 4403} |
| `chromeProcesses` | {'int': 4403} |
| `chromeProfiles` | {'int': 4403} |
| `chromeRendererMaxPssKb` | {'int': 4403} |
| `chromeRendererPssKb` | {'int': 4403} |
| `chromeRenderers` | {'int': 4403} |
| `chromeTabs` | {'int': 4403} |
| `chromeTabsProbedProfiles` | {'int': 4403} |
| `chromeUtilityPssKb` | {'int': 4403} |
| `desktopPssKb` | {'int': 4403} |
| `hostPssKb` | {'int': 4403} |
| `kind` | {'str': 4403} |
| `memAvailableKb` | {'int': 4403} |
| `memTotalKb` | {'int': 4403} |
| `otherPssKb` | {'int': 4403} |
| `processes` | {'int': 4403} |
| `pssFallbackProcesses` | {'int': 4403} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
