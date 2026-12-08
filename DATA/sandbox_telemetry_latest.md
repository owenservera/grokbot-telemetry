# sandbox_telemetry_parse — 2026-12-08 16:04:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2824440 lines=6253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6241 |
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
| `chromeBrowserPssKb` | {'int': 6241} |
| `chromeGpuPssKb` | {'int': 6241} |
| `chromeOtherPssKb` | {'int': 6241} |
| `chromeProcesses` | {'int': 6241} |
| `chromeProfiles` | {'int': 6241} |
| `chromeRendererMaxPssKb` | {'int': 6241} |
| `chromeRendererPssKb` | {'int': 6241} |
| `chromeRenderers` | {'int': 6241} |
| `chromeTabs` | {'int': 6241} |
| `chromeTabsProbedProfiles` | {'int': 6241} |
| `chromeUtilityPssKb` | {'int': 6241} |
| `desktopPssKb` | {'int': 6241} |
| `hostPssKb` | {'int': 6241} |
| `kind` | {'str': 6241} |
| `memAvailableKb` | {'int': 6241} |
| `memTotalKb` | {'int': 6241} |
| `otherPssKb` | {'int': 6241} |
| `processes` | {'int': 6241} |
| `pssFallbackProcesses` | {'int': 6241} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
