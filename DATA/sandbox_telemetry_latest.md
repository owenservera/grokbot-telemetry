# sandbox_telemetry_parse — 2026-12-02 05:35:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2632453 lines=5827
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5817 |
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
| `chromeBrowserPssKb` | {'int': 5817} |
| `chromeGpuPssKb` | {'int': 5817} |
| `chromeOtherPssKb` | {'int': 5817} |
| `chromeProcesses` | {'int': 5817} |
| `chromeProfiles` | {'int': 5817} |
| `chromeRendererMaxPssKb` | {'int': 5817} |
| `chromeRendererPssKb` | {'int': 5817} |
| `chromeRenderers` | {'int': 5817} |
| `chromeTabs` | {'int': 5817} |
| `chromeTabsProbedProfiles` | {'int': 5817} |
| `chromeUtilityPssKb` | {'int': 5817} |
| `desktopPssKb` | {'int': 5817} |
| `hostPssKb` | {'int': 5817} |
| `kind` | {'str': 5817} |
| `memAvailableKb` | {'int': 5817} |
| `memTotalKb` | {'int': 5817} |
| `otherPssKb` | {'int': 5817} |
| `processes` | {'int': 5817} |
| `pssFallbackProcesses` | {'int': 5817} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
