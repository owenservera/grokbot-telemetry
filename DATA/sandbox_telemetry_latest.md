# sandbox_telemetry_parse — 2026-11-29 06:36:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1262131 lines=2796
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2788 |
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
| `chromeBrowserPssKb` | {'int': 2788} |
| `chromeGpuPssKb` | {'int': 2788} |
| `chromeOtherPssKb` | {'int': 2788} |
| `chromeProcesses` | {'int': 2788} |
| `chromeProfiles` | {'int': 2788} |
| `chromeRendererMaxPssKb` | {'int': 2788} |
| `chromeRendererPssKb` | {'int': 2788} |
| `chromeRenderers` | {'int': 2788} |
| `chromeTabs` | {'int': 2788} |
| `chromeTabsProbedProfiles` | {'int': 2788} |
| `chromeUtilityPssKb` | {'int': 2788} |
| `desktopPssKb` | {'int': 2788} |
| `hostPssKb` | {'int': 2788} |
| `kind` | {'str': 2788} |
| `memAvailableKb` | {'int': 2788} |
| `memTotalKb` | {'int': 2788} |
| `otherPssKb` | {'int': 2788} |
| `processes` | {'int': 2788} |
| `pssFallbackProcesses` | {'int': 2788} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
