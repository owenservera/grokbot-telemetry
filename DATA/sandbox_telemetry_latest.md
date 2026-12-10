# sandbox_telemetry_parse — 2026-12-10 03:08:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3511073 lines=7774
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7758 |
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
| `chromeBrowserPssKb` | {'int': 7758} |
| `chromeGpuPssKb` | {'int': 7758} |
| `chromeOtherPssKb` | {'int': 7758} |
| `chromeProcesses` | {'int': 7758} |
| `chromeProfiles` | {'int': 7758} |
| `chromeRendererMaxPssKb` | {'int': 7758} |
| `chromeRendererPssKb` | {'int': 7758} |
| `chromeRenderers` | {'int': 7758} |
| `chromeTabs` | {'int': 7758} |
| `chromeTabsProbedProfiles` | {'int': 7758} |
| `chromeUtilityPssKb` | {'int': 7758} |
| `desktopPssKb` | {'int': 7758} |
| `hostPssKb` | {'int': 7758} |
| `kind` | {'str': 7758} |
| `memAvailableKb` | {'int': 7758} |
| `memTotalKb` | {'int': 7758} |
| `otherPssKb` | {'int': 7758} |
| `processes` | {'int': 7758} |
| `pssFallbackProcesses` | {'int': 7758} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
