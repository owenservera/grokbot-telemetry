# sandbox_telemetry_parse — 2026-12-06 19:22:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1903681 lines=4219
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4207 |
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
| `chromeBrowserPssKb` | {'int': 4207} |
| `chromeGpuPssKb` | {'int': 4207} |
| `chromeOtherPssKb` | {'int': 4207} |
| `chromeProcesses` | {'int': 4207} |
| `chromeProfiles` | {'int': 4207} |
| `chromeRendererMaxPssKb` | {'int': 4207} |
| `chromeRendererPssKb` | {'int': 4207} |
| `chromeRenderers` | {'int': 4207} |
| `chromeTabs` | {'int': 4207} |
| `chromeTabsProbedProfiles` | {'int': 4207} |
| `chromeUtilityPssKb` | {'int': 4207} |
| `desktopPssKb` | {'int': 4207} |
| `hostPssKb` | {'int': 4207} |
| `kind` | {'str': 4207} |
| `memAvailableKb` | {'int': 4207} |
| `memTotalKb` | {'int': 4207} |
| `otherPssKb` | {'int': 4207} |
| `processes` | {'int': 4207} |
| `pssFallbackProcesses` | {'int': 4207} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
