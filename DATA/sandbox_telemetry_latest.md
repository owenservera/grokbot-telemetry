# sandbox_telemetry_parse — 2026-12-07 00:01:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1999136 lines=4430
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4418 |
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
| `chromeBrowserPssKb` | {'int': 4418} |
| `chromeGpuPssKb` | {'int': 4418} |
| `chromeOtherPssKb` | {'int': 4418} |
| `chromeProcesses` | {'int': 4418} |
| `chromeProfiles` | {'int': 4418} |
| `chromeRendererMaxPssKb` | {'int': 4418} |
| `chromeRendererPssKb` | {'int': 4418} |
| `chromeRenderers` | {'int': 4418} |
| `chromeTabs` | {'int': 4418} |
| `chromeTabsProbedProfiles` | {'int': 4418} |
| `chromeUtilityPssKb` | {'int': 4418} |
| `desktopPssKb` | {'int': 4418} |
| `hostPssKb` | {'int': 4418} |
| `kind` | {'str': 4418} |
| `memAvailableKb` | {'int': 4418} |
| `memTotalKb` | {'int': 4418} |
| `otherPssKb` | {'int': 4418} |
| `processes` | {'int': 4418} |
| `pssFallbackProcesses` | {'int': 4418} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
