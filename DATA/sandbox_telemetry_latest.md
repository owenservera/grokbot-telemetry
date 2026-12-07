# sandbox_telemetry_parse — 2026-12-07 13:12:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2272211 lines=5033
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5021 |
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
| `chromeBrowserPssKb` | {'int': 5021} |
| `chromeGpuPssKb` | {'int': 5021} |
| `chromeOtherPssKb` | {'int': 5021} |
| `chromeProcesses` | {'int': 5021} |
| `chromeProfiles` | {'int': 5021} |
| `chromeRendererMaxPssKb` | {'int': 5021} |
| `chromeRendererPssKb` | {'int': 5021} |
| `chromeRenderers` | {'int': 5021} |
| `chromeTabs` | {'int': 5021} |
| `chromeTabsProbedProfiles` | {'int': 5021} |
| `chromeUtilityPssKb` | {'int': 5021} |
| `desktopPssKb` | {'int': 5021} |
| `hostPssKb` | {'int': 5021} |
| `kind` | {'str': 5021} |
| `memAvailableKb` | {'int': 5021} |
| `memTotalKb` | {'int': 5021} |
| `otherPssKb` | {'int': 5021} |
| `processes` | {'int': 5021} |
| `pssFallbackProcesses` | {'int': 5021} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
