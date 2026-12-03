# sandbox_telemetry_parse — 2026-12-03 03:03:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=239188 lines=537
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 527 |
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
| `chromeBrowserPssKb` | {'int': 527} |
| `chromeGpuPssKb` | {'int': 527} |
| `chromeOtherPssKb` | {'int': 527} |
| `chromeProcesses` | {'int': 527} |
| `chromeProfiles` | {'int': 527} |
| `chromeRendererMaxPssKb` | {'int': 527} |
| `chromeRendererPssKb` | {'int': 527} |
| `chromeRenderers` | {'int': 527} |
| `chromeTabs` | {'int': 527} |
| `chromeTabsProbedProfiles` | {'int': 527} |
| `chromeUtilityPssKb` | {'int': 527} |
| `desktopPssKb` | {'int': 527} |
| `hostPssKb` | {'int': 527} |
| `kind` | {'str': 527} |
| `memAvailableKb` | {'int': 527} |
| `memTotalKb` | {'int': 527} |
| `otherPssKb` | {'int': 527} |
| `processes` | {'int': 527} |
| `pssFallbackProcesses` | {'int': 527} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
