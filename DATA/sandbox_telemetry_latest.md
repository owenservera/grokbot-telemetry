# sandbox_telemetry_parse — 2026-12-01 09:35:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2254703 lines=4990
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4982 |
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
| `chromeBrowserPssKb` | {'int': 4982} |
| `chromeGpuPssKb` | {'int': 4982} |
| `chromeOtherPssKb` | {'int': 4982} |
| `chromeProcesses` | {'int': 4982} |
| `chromeProfiles` | {'int': 4982} |
| `chromeRendererMaxPssKb` | {'int': 4982} |
| `chromeRendererPssKb` | {'int': 4982} |
| `chromeRenderers` | {'int': 4982} |
| `chromeTabs` | {'int': 4982} |
| `chromeTabsProbedProfiles` | {'int': 4982} |
| `chromeUtilityPssKb` | {'int': 4982} |
| `desktopPssKb` | {'int': 4982} |
| `hostPssKb` | {'int': 4982} |
| `kind` | {'str': 4982} |
| `memAvailableKb` | {'int': 4982} |
| `memTotalKb` | {'int': 4982} |
| `otherPssKb` | {'int': 4982} |
| `processes` | {'int': 4982} |
| `pssFallbackProcesses` | {'int': 4982} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
