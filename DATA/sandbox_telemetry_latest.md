# sandbox_telemetry_parse — 2026-12-01 18:13:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2420851 lines=5359
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5349 |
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
| `chromeBrowserPssKb` | {'int': 5349} |
| `chromeGpuPssKb` | {'int': 5349} |
| `chromeOtherPssKb` | {'int': 5349} |
| `chromeProcesses` | {'int': 5349} |
| `chromeProfiles` | {'int': 5349} |
| `chromeRendererMaxPssKb` | {'int': 5349} |
| `chromeRendererPssKb` | {'int': 5349} |
| `chromeRenderers` | {'int': 5349} |
| `chromeTabs` | {'int': 5349} |
| `chromeTabsProbedProfiles` | {'int': 5349} |
| `chromeUtilityPssKb` | {'int': 5349} |
| `desktopPssKb` | {'int': 5349} |
| `hostPssKb` | {'int': 5349} |
| `kind` | {'str': 5349} |
| `memAvailableKb` | {'int': 5349} |
| `memTotalKb` | {'int': 5349} |
| `otherPssKb` | {'int': 5349} |
| `processes` | {'int': 5349} |
| `pssFallbackProcesses` | {'int': 5349} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
