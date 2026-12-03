# sandbox_telemetry_parse — 2026-12-03 13:01:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=430022 lines=959
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 949 |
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
| `chromeBrowserPssKb` | {'int': 949} |
| `chromeGpuPssKb` | {'int': 949} |
| `chromeOtherPssKb` | {'int': 949} |
| `chromeProcesses` | {'int': 949} |
| `chromeProfiles` | {'int': 949} |
| `chromeRendererMaxPssKb` | {'int': 949} |
| `chromeRendererPssKb` | {'int': 949} |
| `chromeRenderers` | {'int': 949} |
| `chromeTabs` | {'int': 949} |
| `chromeTabsProbedProfiles` | {'int': 949} |
| `chromeUtilityPssKb` | {'int': 949} |
| `desktopPssKb` | {'int': 949} |
| `hostPssKb` | {'int': 949} |
| `kind` | {'str': 949} |
| `memAvailableKb` | {'int': 949} |
| `memTotalKb` | {'int': 949} |
| `otherPssKb` | {'int': 949} |
| `processes` | {'int': 949} |
| `pssFallbackProcesses` | {'int': 949} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
