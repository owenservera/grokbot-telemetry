# sandbox_telemetry_parse — 2026-12-07 22:51:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2458349 lines=5444
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5432 |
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
| `chromeBrowserPssKb` | {'int': 5432} |
| `chromeGpuPssKb` | {'int': 5432} |
| `chromeOtherPssKb` | {'int': 5432} |
| `chromeProcesses` | {'int': 5432} |
| `chromeProfiles` | {'int': 5432} |
| `chromeRendererMaxPssKb` | {'int': 5432} |
| `chromeRendererPssKb` | {'int': 5432} |
| `chromeRenderers` | {'int': 5432} |
| `chromeTabs` | {'int': 5432} |
| `chromeTabsProbedProfiles` | {'int': 5432} |
| `chromeUtilityPssKb` | {'int': 5432} |
| `desktopPssKb` | {'int': 5432} |
| `hostPssKb` | {'int': 5432} |
| `kind` | {'str': 5432} |
| `memAvailableKb` | {'int': 5432} |
| `memTotalKb` | {'int': 5432} |
| `otherPssKb` | {'int': 5432} |
| `processes` | {'int': 5432} |
| `pssFallbackProcesses` | {'int': 5432} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
