# sandbox_telemetry_parse — 2026-12-07 11:12:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2225112 lines=4929
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4917 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4917} |
| `chromeGpuPssKb` | {'int': 4917} |
| `chromeOtherPssKb` | {'int': 4917} |
| `chromeProcesses` | {'int': 4917} |
| `chromeProfiles` | {'int': 4917} |
| `chromeRendererMaxPssKb` | {'int': 4917} |
| `chromeRendererPssKb` | {'int': 4917} |
| `chromeRenderers` | {'int': 4917} |
| `chromeTabs` | {'int': 4917} |
| `chromeTabsProbedProfiles` | {'int': 4917} |
| `chromeUtilityPssKb` | {'int': 4917} |
| `desktopPssKb` | {'int': 4917} |
| `hostPssKb` | {'int': 4917} |
| `kind` | {'str': 4917} |
| `memAvailableKb` | {'int': 4917} |
| `memTotalKb` | {'int': 4917} |
| `otherPssKb` | {'int': 4917} |
| `processes` | {'int': 4917} |
| `pssFallbackProcesses` | {'int': 4917} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
