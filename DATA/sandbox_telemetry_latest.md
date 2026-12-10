# sandbox_telemetry_parse — 2026-12-10 02:42:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3499309 lines=7748
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7732 |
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
| `chromeBrowserPssKb` | {'int': 7732} |
| `chromeGpuPssKb` | {'int': 7732} |
| `chromeOtherPssKb` | {'int': 7732} |
| `chromeProcesses` | {'int': 7732} |
| `chromeProfiles` | {'int': 7732} |
| `chromeRendererMaxPssKb` | {'int': 7732} |
| `chromeRendererPssKb` | {'int': 7732} |
| `chromeRenderers` | {'int': 7732} |
| `chromeTabs` | {'int': 7732} |
| `chromeTabsProbedProfiles` | {'int': 7732} |
| `chromeUtilityPssKb` | {'int': 7732} |
| `desktopPssKb` | {'int': 7732} |
| `hostPssKb` | {'int': 7732} |
| `kind` | {'str': 7732} |
| `memAvailableKb` | {'int': 7732} |
| `memTotalKb` | {'int': 7732} |
| `otherPssKb` | {'int': 7732} |
| `processes` | {'int': 7732} |
| `pssFallbackProcesses` | {'int': 7732} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
