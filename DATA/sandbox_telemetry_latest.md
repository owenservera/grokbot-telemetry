# sandbox_telemetry_parse — 2026-12-05 19:29:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1447695 lines=3211
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3199 |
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
| `chromeBrowserPssKb` | {'int': 3199} |
| `chromeGpuPssKb` | {'int': 3199} |
| `chromeOtherPssKb` | {'int': 3199} |
| `chromeProcesses` | {'int': 3199} |
| `chromeProfiles` | {'int': 3199} |
| `chromeRendererMaxPssKb` | {'int': 3199} |
| `chromeRendererPssKb` | {'int': 3199} |
| `chromeRenderers` | {'int': 3199} |
| `chromeTabs` | {'int': 3199} |
| `chromeTabsProbedProfiles` | {'int': 3199} |
| `chromeUtilityPssKb` | {'int': 3199} |
| `desktopPssKb` | {'int': 3199} |
| `hostPssKb` | {'int': 3199} |
| `kind` | {'str': 3199} |
| `memAvailableKb` | {'int': 3199} |
| `memTotalKb` | {'int': 3199} |
| `otherPssKb` | {'int': 3199} |
| `processes` | {'int': 3199} |
| `pssFallbackProcesses` | {'int': 3199} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
