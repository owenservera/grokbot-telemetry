# sandbox_telemetry_parse — 2026-12-09 18:22:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3340020 lines=7396
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7380 |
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
| `chromeBrowserPssKb` | {'int': 7380} |
| `chromeGpuPssKb` | {'int': 7380} |
| `chromeOtherPssKb` | {'int': 7380} |
| `chromeProcesses` | {'int': 7380} |
| `chromeProfiles` | {'int': 7380} |
| `chromeRendererMaxPssKb` | {'int': 7380} |
| `chromeRendererPssKb` | {'int': 7380} |
| `chromeRenderers` | {'int': 7380} |
| `chromeTabs` | {'int': 7380} |
| `chromeTabsProbedProfiles` | {'int': 7380} |
| `chromeUtilityPssKb` | {'int': 7380} |
| `desktopPssKb` | {'int': 7380} |
| `hostPssKb` | {'int': 7380} |
| `kind` | {'str': 7380} |
| `memAvailableKb` | {'int': 7380} |
| `memTotalKb` | {'int': 7380} |
| `otherPssKb` | {'int': 7380} |
| `processes` | {'int': 7380} |
| `pssFallbackProcesses` | {'int': 7380} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
