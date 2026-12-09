# sandbox_telemetry_parse — 2026-12-09 16:21:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3300609 lines=7309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7293 |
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
| `chromeBrowserPssKb` | {'int': 7293} |
| `chromeGpuPssKb` | {'int': 7293} |
| `chromeOtherPssKb` | {'int': 7293} |
| `chromeProcesses` | {'int': 7293} |
| `chromeProfiles` | {'int': 7293} |
| `chromeRendererMaxPssKb` | {'int': 7293} |
| `chromeRendererPssKb` | {'int': 7293} |
| `chromeRenderers` | {'int': 7293} |
| `chromeTabs` | {'int': 7293} |
| `chromeTabsProbedProfiles` | {'int': 7293} |
| `chromeUtilityPssKb` | {'int': 7293} |
| `desktopPssKb` | {'int': 7293} |
| `hostPssKb` | {'int': 7293} |
| `kind` | {'str': 7293} |
| `memAvailableKb` | {'int': 7293} |
| `memTotalKb` | {'int': 7293} |
| `otherPssKb` | {'int': 7293} |
| `processes` | {'int': 7293} |
| `pssFallbackProcesses` | {'int': 7293} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
