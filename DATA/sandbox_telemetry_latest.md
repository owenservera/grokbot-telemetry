# sandbox_telemetry_parse — 2026-11-29 02:47:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1177515 lines=2609
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2601 |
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
| `chromeBrowserPssKb` | {'int': 2601} |
| `chromeGpuPssKb` | {'int': 2601} |
| `chromeOtherPssKb` | {'int': 2601} |
| `chromeProcesses` | {'int': 2601} |
| `chromeProfiles` | {'int': 2601} |
| `chromeRendererMaxPssKb` | {'int': 2601} |
| `chromeRendererPssKb` | {'int': 2601} |
| `chromeRenderers` | {'int': 2601} |
| `chromeTabs` | {'int': 2601} |
| `chromeTabsProbedProfiles` | {'int': 2601} |
| `chromeUtilityPssKb` | {'int': 2601} |
| `desktopPssKb` | {'int': 2601} |
| `hostPssKb` | {'int': 2601} |
| `kind` | {'str': 2601} |
| `memAvailableKb` | {'int': 2601} |
| `memTotalKb` | {'int': 2601} |
| `otherPssKb` | {'int': 2601} |
| `processes` | {'int': 2601} |
| `pssFallbackProcesses` | {'int': 2601} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
