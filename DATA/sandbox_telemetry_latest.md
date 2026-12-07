# sandbox_telemetry_parse — 2026-12-07 06:29:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2121828 lines=4701
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4689 |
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
| `chromeBrowserPssKb` | {'int': 4689} |
| `chromeGpuPssKb` | {'int': 4689} |
| `chromeOtherPssKb` | {'int': 4689} |
| `chromeProcesses` | {'int': 4689} |
| `chromeProfiles` | {'int': 4689} |
| `chromeRendererMaxPssKb` | {'int': 4689} |
| `chromeRendererPssKb` | {'int': 4689} |
| `chromeRenderers` | {'int': 4689} |
| `chromeTabs` | {'int': 4689} |
| `chromeTabsProbedProfiles` | {'int': 4689} |
| `chromeUtilityPssKb` | {'int': 4689} |
| `desktopPssKb` | {'int': 4689} |
| `hostPssKb` | {'int': 4689} |
| `kind` | {'str': 4689} |
| `memAvailableKb` | {'int': 4689} |
| `memTotalKb` | {'int': 4689} |
| `otherPssKb` | {'int': 4689} |
| `processes` | {'int': 4689} |
| `pssFallbackProcesses` | {'int': 4689} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
