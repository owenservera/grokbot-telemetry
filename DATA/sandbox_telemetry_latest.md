# sandbox_telemetry_parse — 2026-12-01 02:35:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2129449 lines=4713
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4705 |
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
| `chromeBrowserPssKb` | {'int': 4705} |
| `chromeGpuPssKb` | {'int': 4705} |
| `chromeOtherPssKb` | {'int': 4705} |
| `chromeProcesses` | {'int': 4705} |
| `chromeProfiles` | {'int': 4705} |
| `chromeRendererMaxPssKb` | {'int': 4705} |
| `chromeRendererPssKb` | {'int': 4705} |
| `chromeRenderers` | {'int': 4705} |
| `chromeTabs` | {'int': 4705} |
| `chromeTabsProbedProfiles` | {'int': 4705} |
| `chromeUtilityPssKb` | {'int': 4705} |
| `desktopPssKb` | {'int': 4705} |
| `hostPssKb` | {'int': 4705} |
| `kind` | {'str': 4705} |
| `memAvailableKb` | {'int': 4705} |
| `memTotalKb` | {'int': 4705} |
| `otherPssKb` | {'int': 4705} |
| `processes` | {'int': 4705} |
| `pssFallbackProcesses` | {'int': 4705} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
