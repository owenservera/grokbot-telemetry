# sandbox_telemetry_parse — 2026-12-10 17:40:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3811847 lines=8440
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8422 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8422} |
| `chromeGpuPssKb` | {'int': 8422} |
| `chromeOtherPssKb` | {'int': 8422} |
| `chromeProcesses` | {'int': 8422} |
| `chromeProfiles` | {'int': 8422} |
| `chromeRendererMaxPssKb` | {'int': 8422} |
| `chromeRendererPssKb` | {'int': 8422} |
| `chromeRenderers` | {'int': 8422} |
| `chromeTabs` | {'int': 8422} |
| `chromeTabsProbedProfiles` | {'int': 8422} |
| `chromeUtilityPssKb` | {'int': 8422} |
| `desktopPssKb` | {'int': 8422} |
| `hostPssKb` | {'int': 8422} |
| `kind` | {'str': 8422} |
| `memAvailableKb` | {'int': 8422} |
| `memTotalKb` | {'int': 8422} |
| `otherPssKb` | {'int': 8422} |
| `processes` | {'int': 8422} |
| `pssFallbackProcesses` | {'int': 8422} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
