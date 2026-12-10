# sandbox_telemetry_parse — 2026-12-10 01:34:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3478057 lines=7701
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7685 |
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
| `chromeBrowserPssKb` | {'int': 7685} |
| `chromeGpuPssKb` | {'int': 7685} |
| `chromeOtherPssKb` | {'int': 7685} |
| `chromeProcesses` | {'int': 7685} |
| `chromeProfiles` | {'int': 7685} |
| `chromeRendererMaxPssKb` | {'int': 7685} |
| `chromeRendererPssKb` | {'int': 7685} |
| `chromeRenderers` | {'int': 7685} |
| `chromeTabs` | {'int': 7685} |
| `chromeTabsProbedProfiles` | {'int': 7685} |
| `chromeUtilityPssKb` | {'int': 7685} |
| `desktopPssKb` | {'int': 7685} |
| `hostPssKb` | {'int': 7685} |
| `kind` | {'str': 7685} |
| `memAvailableKb` | {'int': 7685} |
| `memTotalKb` | {'int': 7685} |
| `otherPssKb` | {'int': 7685} |
| `processes` | {'int': 7685} |
| `pssFallbackProcesses` | {'int': 7685} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
