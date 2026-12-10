# sandbox_telemetry_parse — 2026-12-10 10:12:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3660880 lines=8105
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8089 |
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
| `chromeBrowserPssKb` | {'int': 8089} |
| `chromeGpuPssKb` | {'int': 8089} |
| `chromeOtherPssKb` | {'int': 8089} |
| `chromeProcesses` | {'int': 8089} |
| `chromeProfiles` | {'int': 8089} |
| `chromeRendererMaxPssKb` | {'int': 8089} |
| `chromeRendererPssKb` | {'int': 8089} |
| `chromeRenderers` | {'int': 8089} |
| `chromeTabs` | {'int': 8089} |
| `chromeTabsProbedProfiles` | {'int': 8089} |
| `chromeUtilityPssKb` | {'int': 8089} |
| `desktopPssKb` | {'int': 8089} |
| `hostPssKb` | {'int': 8089} |
| `kind` | {'str': 8089} |
| `memAvailableKb` | {'int': 8089} |
| `memTotalKb` | {'int': 8089} |
| `otherPssKb` | {'int': 8089} |
| `processes` | {'int': 8089} |
| `pssFallbackProcesses` | {'int': 8089} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
