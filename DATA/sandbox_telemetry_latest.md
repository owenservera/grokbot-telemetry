# sandbox_telemetry_parse — 2026-12-02 12:44:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2771741 lines=6135
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6125 |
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
| `chromeBrowserPssKb` | {'int': 6125} |
| `chromeGpuPssKb` | {'int': 6125} |
| `chromeOtherPssKb` | {'int': 6125} |
| `chromeProcesses` | {'int': 6125} |
| `chromeProfiles` | {'int': 6125} |
| `chromeRendererMaxPssKb` | {'int': 6125} |
| `chromeRendererPssKb` | {'int': 6125} |
| `chromeRenderers` | {'int': 6125} |
| `chromeTabs` | {'int': 6125} |
| `chromeTabsProbedProfiles` | {'int': 6125} |
| `chromeUtilityPssKb` | {'int': 6125} |
| `desktopPssKb` | {'int': 6125} |
| `hostPssKb` | {'int': 6125} |
| `kind` | {'str': 6125} |
| `memAvailableKb` | {'int': 6125} |
| `memTotalKb` | {'int': 6125} |
| `otherPssKb` | {'int': 6125} |
| `processes` | {'int': 6125} |
| `pssFallbackProcesses` | {'int': 6125} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
