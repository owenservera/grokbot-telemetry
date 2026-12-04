# sandbox_telemetry_parse — 2026-12-04 12:18:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=875655 lines=1946
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1934 |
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
| `chromeBrowserPssKb` | {'int': 1934} |
| `chromeGpuPssKb` | {'int': 1934} |
| `chromeOtherPssKb` | {'int': 1934} |
| `chromeProcesses` | {'int': 1934} |
| `chromeProfiles` | {'int': 1934} |
| `chromeRendererMaxPssKb` | {'int': 1934} |
| `chromeRendererPssKb` | {'int': 1934} |
| `chromeRenderers` | {'int': 1934} |
| `chromeTabs` | {'int': 1934} |
| `chromeTabsProbedProfiles` | {'int': 1934} |
| `chromeUtilityPssKb` | {'int': 1934} |
| `desktopPssKb` | {'int': 1934} |
| `hostPssKb` | {'int': 1934} |
| `kind` | {'str': 1934} |
| `memAvailableKb` | {'int': 1934} |
| `memTotalKb` | {'int': 1934} |
| `otherPssKb` | {'int': 1934} |
| `processes` | {'int': 1934} |
| `pssFallbackProcesses` | {'int': 1934} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
