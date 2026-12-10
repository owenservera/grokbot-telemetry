# sandbox_telemetry_parse — 2026-12-10 20:07:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3862571 lines=8552
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8534 |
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
| `chromeBrowserPssKb` | {'int': 8534} |
| `chromeGpuPssKb` | {'int': 8534} |
| `chromeOtherPssKb` | {'int': 8534} |
| `chromeProcesses` | {'int': 8534} |
| `chromeProfiles` | {'int': 8534} |
| `chromeRendererMaxPssKb` | {'int': 8534} |
| `chromeRendererPssKb` | {'int': 8534} |
| `chromeRenderers` | {'int': 8534} |
| `chromeTabs` | {'int': 8534} |
| `chromeTabsProbedProfiles` | {'int': 8534} |
| `chromeUtilityPssKb` | {'int': 8534} |
| `desktopPssKb` | {'int': 8534} |
| `hostPssKb` | {'int': 8534} |
| `kind` | {'str': 8534} |
| `memAvailableKb` | {'int': 8534} |
| `memTotalKb` | {'int': 8534} |
| `otherPssKb` | {'int': 8534} |
| `processes` | {'int': 8534} |
| `pssFallbackProcesses` | {'int': 8534} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
