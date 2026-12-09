# sandbox_telemetry_parse — 2026-12-09 21:34:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3399363 lines=7527
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7511 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7511} |
| `chromeGpuPssKb` | {'int': 7511} |
| `chromeOtherPssKb` | {'int': 7511} |
| `chromeProcesses` | {'int': 7511} |
| `chromeProfiles` | {'int': 7511} |
| `chromeRendererMaxPssKb` | {'int': 7511} |
| `chromeRendererPssKb` | {'int': 7511} |
| `chromeRenderers` | {'int': 7511} |
| `chromeTabs` | {'int': 7511} |
| `chromeTabsProbedProfiles` | {'int': 7511} |
| `chromeUtilityPssKb` | {'int': 7511} |
| `desktopPssKb` | {'int': 7511} |
| `hostPssKb` | {'int': 7511} |
| `kind` | {'str': 7511} |
| `memAvailableKb` | {'int': 7511} |
| `memTotalKb` | {'int': 7511} |
| `otherPssKb` | {'int': 7511} |
| `processes` | {'int': 7511} |
| `pssFallbackProcesses` | {'int': 7511} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
