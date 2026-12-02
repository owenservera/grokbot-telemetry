# sandbox_telemetry_parse — 2026-12-02 04:06:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2605328 lines=5767
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5757 |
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
| `chromeBrowserPssKb` | {'int': 5757} |
| `chromeGpuPssKb` | {'int': 5757} |
| `chromeOtherPssKb` | {'int': 5757} |
| `chromeProcesses` | {'int': 5757} |
| `chromeProfiles` | {'int': 5757} |
| `chromeRendererMaxPssKb` | {'int': 5757} |
| `chromeRendererPssKb` | {'int': 5757} |
| `chromeRenderers` | {'int': 5757} |
| `chromeTabs` | {'int': 5757} |
| `chromeTabsProbedProfiles` | {'int': 5757} |
| `chromeUtilityPssKb` | {'int': 5757} |
| `desktopPssKb` | {'int': 5757} |
| `hostPssKb` | {'int': 5757} |
| `kind` | {'str': 5757} |
| `memAvailableKb` | {'int': 5757} |
| `memTotalKb` | {'int': 5757} |
| `otherPssKb` | {'int': 5757} |
| `processes` | {'int': 5757} |
| `pssFallbackProcesses` | {'int': 5757} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
