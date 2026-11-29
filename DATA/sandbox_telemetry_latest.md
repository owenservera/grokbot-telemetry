# sandbox_telemetry_parse — 2026-11-29 21:27:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1567140 lines=3470
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3462 |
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
| `chromeBrowserPssKb` | {'int': 3462} |
| `chromeGpuPssKb` | {'int': 3462} |
| `chromeOtherPssKb` | {'int': 3462} |
| `chromeProcesses` | {'int': 3462} |
| `chromeProfiles` | {'int': 3462} |
| `chromeRendererMaxPssKb` | {'int': 3462} |
| `chromeRendererPssKb` | {'int': 3462} |
| `chromeRenderers` | {'int': 3462} |
| `chromeTabs` | {'int': 3462} |
| `chromeTabsProbedProfiles` | {'int': 3462} |
| `chromeUtilityPssKb` | {'int': 3462} |
| `desktopPssKb` | {'int': 3462} |
| `hostPssKb` | {'int': 3462} |
| `kind` | {'str': 3462} |
| `memAvailableKb` | {'int': 3462} |
| `memTotalKb` | {'int': 3462} |
| `otherPssKb` | {'int': 3462} |
| `processes` | {'int': 3462} |
| `pssFallbackProcesses` | {'int': 3462} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
