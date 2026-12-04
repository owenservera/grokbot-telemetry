# sandbox_telemetry_parse — 2026-12-04 01:06:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=664332 lines=1477
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1467 |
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
| `chromeBrowserPssKb` | {'int': 1467} |
| `chromeGpuPssKb` | {'int': 1467} |
| `chromeOtherPssKb` | {'int': 1467} |
| `chromeProcesses` | {'int': 1467} |
| `chromeProfiles` | {'int': 1467} |
| `chromeRendererMaxPssKb` | {'int': 1467} |
| `chromeRendererPssKb` | {'int': 1467} |
| `chromeRenderers` | {'int': 1467} |
| `chromeTabs` | {'int': 1467} |
| `chromeTabsProbedProfiles` | {'int': 1467} |
| `chromeUtilityPssKb` | {'int': 1467} |
| `desktopPssKb` | {'int': 1467} |
| `hostPssKb` | {'int': 1467} |
| `kind` | {'str': 1467} |
| `memAvailableKb` | {'int': 1467} |
| `memTotalKb` | {'int': 1467} |
| `otherPssKb` | {'int': 1467} |
| `processes` | {'int': 1467} |
| `pssFallbackProcesses` | {'int': 1467} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
