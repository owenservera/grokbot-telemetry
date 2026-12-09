# sandbox_telemetry_parse — 2026-12-09 19:55:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3368559 lines=7459
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7443 |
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
| `chromeBrowserPssKb` | {'int': 7443} |
| `chromeGpuPssKb` | {'int': 7443} |
| `chromeOtherPssKb` | {'int': 7443} |
| `chromeProcesses` | {'int': 7443} |
| `chromeProfiles` | {'int': 7443} |
| `chromeRendererMaxPssKb` | {'int': 7443} |
| `chromeRendererPssKb` | {'int': 7443} |
| `chromeRenderers` | {'int': 7443} |
| `chromeTabs` | {'int': 7443} |
| `chromeTabsProbedProfiles` | {'int': 7443} |
| `chromeUtilityPssKb` | {'int': 7443} |
| `desktopPssKb` | {'int': 7443} |
| `hostPssKb` | {'int': 7443} |
| `kind` | {'str': 7443} |
| `memAvailableKb` | {'int': 7443} |
| `memTotalKb` | {'int': 7443} |
| `otherPssKb` | {'int': 7443} |
| `processes` | {'int': 7443} |
| `pssFallbackProcesses` | {'int': 7443} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
