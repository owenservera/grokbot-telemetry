# sandbox_telemetry_parse — 2026-12-10 16:36:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3791470 lines=8395
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8377 |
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
| `chromeBrowserPssKb` | {'int': 8377} |
| `chromeGpuPssKb` | {'int': 8377} |
| `chromeOtherPssKb` | {'int': 8377} |
| `chromeProcesses` | {'int': 8377} |
| `chromeProfiles` | {'int': 8377} |
| `chromeRendererMaxPssKb` | {'int': 8377} |
| `chromeRendererPssKb` | {'int': 8377} |
| `chromeRenderers` | {'int': 8377} |
| `chromeTabs` | {'int': 8377} |
| `chromeTabsProbedProfiles` | {'int': 8377} |
| `chromeUtilityPssKb` | {'int': 8377} |
| `desktopPssKb` | {'int': 8377} |
| `hostPssKb` | {'int': 8377} |
| `kind` | {'str': 8377} |
| `memAvailableKb` | {'int': 8377} |
| `memTotalKb` | {'int': 8377} |
| `otherPssKb` | {'int': 8377} |
| `processes` | {'int': 8377} |
| `pssFallbackProcesses` | {'int': 8377} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
