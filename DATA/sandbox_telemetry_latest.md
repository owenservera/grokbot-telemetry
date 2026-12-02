# sandbox_telemetry_parse — 2026-12-02 05:57:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2641048 lines=5846
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5836 |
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
| `chromeBrowserPssKb` | {'int': 5836} |
| `chromeGpuPssKb` | {'int': 5836} |
| `chromeOtherPssKb` | {'int': 5836} |
| `chromeProcesses` | {'int': 5836} |
| `chromeProfiles` | {'int': 5836} |
| `chromeRendererMaxPssKb` | {'int': 5836} |
| `chromeRendererPssKb` | {'int': 5836} |
| `chromeRenderers` | {'int': 5836} |
| `chromeTabs` | {'int': 5836} |
| `chromeTabsProbedProfiles` | {'int': 5836} |
| `chromeUtilityPssKb` | {'int': 5836} |
| `desktopPssKb` | {'int': 5836} |
| `hostPssKb` | {'int': 5836} |
| `kind` | {'str': 5836} |
| `memAvailableKb` | {'int': 5836} |
| `memTotalKb` | {'int': 5836} |
| `otherPssKb` | {'int': 5836} |
| `processes` | {'int': 5836} |
| `pssFallbackProcesses` | {'int': 5836} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
