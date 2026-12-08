# sandbox_telemetry_parse — 2026-12-08 12:39:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2757952 lines=6106
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6094 |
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
| `chromeBrowserPssKb` | {'int': 6094} |
| `chromeGpuPssKb` | {'int': 6094} |
| `chromeOtherPssKb` | {'int': 6094} |
| `chromeProcesses` | {'int': 6094} |
| `chromeProfiles` | {'int': 6094} |
| `chromeRendererMaxPssKb` | {'int': 6094} |
| `chromeRendererPssKb` | {'int': 6094} |
| `chromeRenderers` | {'int': 6094} |
| `chromeTabs` | {'int': 6094} |
| `chromeTabsProbedProfiles` | {'int': 6094} |
| `chromeUtilityPssKb` | {'int': 6094} |
| `desktopPssKb` | {'int': 6094} |
| `hostPssKb` | {'int': 6094} |
| `kind` | {'str': 6094} |
| `memAvailableKb` | {'int': 6094} |
| `memTotalKb` | {'int': 6094} |
| `otherPssKb` | {'int': 6094} |
| `processes` | {'int': 6094} |
| `pssFallbackProcesses` | {'int': 6094} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
