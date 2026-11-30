# sandbox_telemetry_parse — 2026-11-30 16:57:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1953063 lines=4323
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4315 |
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
| `chromeBrowserPssKb` | {'int': 4315} |
| `chromeGpuPssKb` | {'int': 4315} |
| `chromeOtherPssKb` | {'int': 4315} |
| `chromeProcesses` | {'int': 4315} |
| `chromeProfiles` | {'int': 4315} |
| `chromeRendererMaxPssKb` | {'int': 4315} |
| `chromeRendererPssKb` | {'int': 4315} |
| `chromeRenderers` | {'int': 4315} |
| `chromeTabs` | {'int': 4315} |
| `chromeTabsProbedProfiles` | {'int': 4315} |
| `chromeUtilityPssKb` | {'int': 4315} |
| `desktopPssKb` | {'int': 4315} |
| `hostPssKb` | {'int': 4315} |
| `kind` | {'str': 4315} |
| `memAvailableKb` | {'int': 4315} |
| `memTotalKb` | {'int': 4315} |
| `otherPssKb` | {'int': 4315} |
| `processes` | {'int': 4315} |
| `pssFallbackProcesses` | {'int': 4315} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
