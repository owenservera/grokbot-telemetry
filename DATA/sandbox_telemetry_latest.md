# sandbox_telemetry_parse — 2026-11-29 04:33:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1215969 lines=2694
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2686 |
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
| `chromeBrowserPssKb` | {'int': 2686} |
| `chromeGpuPssKb` | {'int': 2686} |
| `chromeOtherPssKb` | {'int': 2686} |
| `chromeProcesses` | {'int': 2686} |
| `chromeProfiles` | {'int': 2686} |
| `chromeRendererMaxPssKb` | {'int': 2686} |
| `chromeRendererPssKb` | {'int': 2686} |
| `chromeRenderers` | {'int': 2686} |
| `chromeTabs` | {'int': 2686} |
| `chromeTabsProbedProfiles` | {'int': 2686} |
| `chromeUtilityPssKb` | {'int': 2686} |
| `desktopPssKb` | {'int': 2686} |
| `hostPssKb` | {'int': 2686} |
| `kind` | {'str': 2686} |
| `memAvailableKb` | {'int': 2686} |
| `memTotalKb` | {'int': 2686} |
| `otherPssKb` | {'int': 2686} |
| `processes` | {'int': 2686} |
| `pssFallbackProcesses` | {'int': 2686} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
