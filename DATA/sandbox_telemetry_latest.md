# sandbox_telemetry_parse — 2026-11-30 07:34:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1761209 lines=3899
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3891 |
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
| `chromeBrowserPssKb` | {'int': 3891} |
| `chromeGpuPssKb` | {'int': 3891} |
| `chromeOtherPssKb` | {'int': 3891} |
| `chromeProcesses` | {'int': 3891} |
| `chromeProfiles` | {'int': 3891} |
| `chromeRendererMaxPssKb` | {'int': 3891} |
| `chromeRendererPssKb` | {'int': 3891} |
| `chromeRenderers` | {'int': 3891} |
| `chromeTabs` | {'int': 3891} |
| `chromeTabsProbedProfiles` | {'int': 3891} |
| `chromeUtilityPssKb` | {'int': 3891} |
| `desktopPssKb` | {'int': 3891} |
| `hostPssKb` | {'int': 3891} |
| `kind` | {'str': 3891} |
| `memAvailableKb` | {'int': 3891} |
| `memTotalKb` | {'int': 3891} |
| `otherPssKb` | {'int': 3891} |
| `processes` | {'int': 3891} |
| `pssFallbackProcesses` | {'int': 3891} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
