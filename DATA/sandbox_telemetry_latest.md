# sandbox_telemetry_parse — 2026-12-04 15:22:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=938980 lines=2086
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2074 |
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
| `chromeBrowserPssKb` | {'int': 2074} |
| `chromeGpuPssKb` | {'int': 2074} |
| `chromeOtherPssKb` | {'int': 2074} |
| `chromeProcesses` | {'int': 2074} |
| `chromeProfiles` | {'int': 2074} |
| `chromeRendererMaxPssKb` | {'int': 2074} |
| `chromeRendererPssKb` | {'int': 2074} |
| `chromeRenderers` | {'int': 2074} |
| `chromeTabs` | {'int': 2074} |
| `chromeTabsProbedProfiles` | {'int': 2074} |
| `chromeUtilityPssKb` | {'int': 2074} |
| `desktopPssKb` | {'int': 2074} |
| `hostPssKb` | {'int': 2074} |
| `kind` | {'str': 2074} |
| `memAvailableKb` | {'int': 2074} |
| `memTotalKb` | {'int': 2074} |
| `otherPssKb` | {'int': 2074} |
| `processes` | {'int': 2074} |
| `pssFallbackProcesses` | {'int': 2074} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
