# sandbox_telemetry_parse — 2026-12-10 02:11:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3489810 lines=7727
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7711 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7711} |
| `chromeGpuPssKb` | {'int': 7711} |
| `chromeOtherPssKb` | {'int': 7711} |
| `chromeProcesses` | {'int': 7711} |
| `chromeProfiles` | {'int': 7711} |
| `chromeRendererMaxPssKb` | {'int': 7711} |
| `chromeRendererPssKb` | {'int': 7711} |
| `chromeRenderers` | {'int': 7711} |
| `chromeTabs` | {'int': 7711} |
| `chromeTabsProbedProfiles` | {'int': 7711} |
| `chromeUtilityPssKb` | {'int': 7711} |
| `desktopPssKb` | {'int': 7711} |
| `hostPssKb` | {'int': 7711} |
| `kind` | {'str': 7711} |
| `memAvailableKb` | {'int': 7711} |
| `memTotalKb` | {'int': 7711} |
| `otherPssKb` | {'int': 7711} |
| `processes` | {'int': 7711} |
| `pssFallbackProcesses` | {'int': 7711} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
