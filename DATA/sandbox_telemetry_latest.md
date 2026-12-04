# sandbox_telemetry_parse — 2026-12-04 14:59:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=932643 lines=2072
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2060 |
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
| `chromeBrowserPssKb` | {'int': 2060} |
| `chromeGpuPssKb` | {'int': 2060} |
| `chromeOtherPssKb` | {'int': 2060} |
| `chromeProcesses` | {'int': 2060} |
| `chromeProfiles` | {'int': 2060} |
| `chromeRendererMaxPssKb` | {'int': 2060} |
| `chromeRendererPssKb` | {'int': 2060} |
| `chromeRenderers` | {'int': 2060} |
| `chromeTabs` | {'int': 2060} |
| `chromeTabsProbedProfiles` | {'int': 2060} |
| `chromeUtilityPssKb` | {'int': 2060} |
| `desktopPssKb` | {'int': 2060} |
| `hostPssKb` | {'int': 2060} |
| `kind` | {'str': 2060} |
| `memAvailableKb` | {'int': 2060} |
| `memTotalKb` | {'int': 2060} |
| `otherPssKb` | {'int': 2060} |
| `processes` | {'int': 2060} |
| `pssFallbackProcesses` | {'int': 2060} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
