# sandbox_telemetry_parse — 2026-12-01 19:11:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2435768 lines=5392
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5382 |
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
| `chromeBrowserPssKb` | {'int': 5382} |
| `chromeGpuPssKb` | {'int': 5382} |
| `chromeOtherPssKb` | {'int': 5382} |
| `chromeProcesses` | {'int': 5382} |
| `chromeProfiles` | {'int': 5382} |
| `chromeRendererMaxPssKb` | {'int': 5382} |
| `chromeRendererPssKb` | {'int': 5382} |
| `chromeRenderers` | {'int': 5382} |
| `chromeTabs` | {'int': 5382} |
| `chromeTabsProbedProfiles` | {'int': 5382} |
| `chromeUtilityPssKb` | {'int': 5382} |
| `desktopPssKb` | {'int': 5382} |
| `hostPssKb` | {'int': 5382} |
| `kind` | {'str': 5382} |
| `memAvailableKb` | {'int': 5382} |
| `memTotalKb` | {'int': 5382} |
| `otherPssKb` | {'int': 5382} |
| `processes` | {'int': 5382} |
| `pssFallbackProcesses` | {'int': 5382} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
