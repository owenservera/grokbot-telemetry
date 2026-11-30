# sandbox_telemetry_parse — 2026-11-30 10:38:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1818659 lines=4026
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4018 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4018} |
| `chromeGpuPssKb` | {'int': 4018} |
| `chromeOtherPssKb` | {'int': 4018} |
| `chromeProcesses` | {'int': 4018} |
| `chromeProfiles` | {'int': 4018} |
| `chromeRendererMaxPssKb` | {'int': 4018} |
| `chromeRendererPssKb` | {'int': 4018} |
| `chromeRenderers` | {'int': 4018} |
| `chromeTabs` | {'int': 4018} |
| `chromeTabsProbedProfiles` | {'int': 4018} |
| `chromeUtilityPssKb` | {'int': 4018} |
| `desktopPssKb` | {'int': 4018} |
| `hostPssKb` | {'int': 4018} |
| `kind` | {'str': 4018} |
| `memAvailableKb` | {'int': 4018} |
| `memTotalKb` | {'int': 4018} |
| `otherPssKb` | {'int': 4018} |
| `processes` | {'int': 4018} |
| `pssFallbackProcesses` | {'int': 4018} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
