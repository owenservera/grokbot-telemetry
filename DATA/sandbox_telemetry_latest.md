# sandbox_telemetry_parse — 2026-11-29 10:39:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1349895 lines=2990
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2982 |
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
| `chromeBrowserPssKb` | {'int': 2982} |
| `chromeGpuPssKb` | {'int': 2982} |
| `chromeOtherPssKb` | {'int': 2982} |
| `chromeProcesses` | {'int': 2982} |
| `chromeProfiles` | {'int': 2982} |
| `chromeRendererMaxPssKb` | {'int': 2982} |
| `chromeRendererPssKb` | {'int': 2982} |
| `chromeRenderers` | {'int': 2982} |
| `chromeTabs` | {'int': 2982} |
| `chromeTabsProbedProfiles` | {'int': 2982} |
| `chromeUtilityPssKb` | {'int': 2982} |
| `desktopPssKb` | {'int': 2982} |
| `hostPssKb` | {'int': 2982} |
| `kind` | {'str': 2982} |
| `memAvailableKb` | {'int': 2982} |
| `memTotalKb` | {'int': 2982} |
| `otherPssKb` | {'int': 2982} |
| `processes` | {'int': 2982} |
| `pssFallbackProcesses` | {'int': 2982} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
