# sandbox_telemetry_parse — 2026-12-01 21:16:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2471938 lines=5472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5462 |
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
| `chromeBrowserPssKb` | {'int': 5462} |
| `chromeGpuPssKb` | {'int': 5462} |
| `chromeOtherPssKb` | {'int': 5462} |
| `chromeProcesses` | {'int': 5462} |
| `chromeProfiles` | {'int': 5462} |
| `chromeRendererMaxPssKb` | {'int': 5462} |
| `chromeRendererPssKb` | {'int': 5462} |
| `chromeRenderers` | {'int': 5462} |
| `chromeTabs` | {'int': 5462} |
| `chromeTabsProbedProfiles` | {'int': 5462} |
| `chromeUtilityPssKb` | {'int': 5462} |
| `desktopPssKb` | {'int': 5462} |
| `hostPssKb` | {'int': 5462} |
| `kind` | {'str': 5462} |
| `memAvailableKb` | {'int': 5462} |
| `memTotalKb` | {'int': 5462} |
| `otherPssKb` | {'int': 5462} |
| `processes` | {'int': 5462} |
| `pssFallbackProcesses` | {'int': 5462} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
