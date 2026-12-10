# sandbox_telemetry_parse — 2026-12-10 18:59:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3838115 lines=8498
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8480 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8480} |
| `chromeGpuPssKb` | {'int': 8480} |
| `chromeOtherPssKb` | {'int': 8480} |
| `chromeProcesses` | {'int': 8480} |
| `chromeProfiles` | {'int': 8480} |
| `chromeRendererMaxPssKb` | {'int': 8480} |
| `chromeRendererPssKb` | {'int': 8480} |
| `chromeRenderers` | {'int': 8480} |
| `chromeTabs` | {'int': 8480} |
| `chromeTabsProbedProfiles` | {'int': 8480} |
| `chromeUtilityPssKb` | {'int': 8480} |
| `desktopPssKb` | {'int': 8480} |
| `hostPssKb` | {'int': 8480} |
| `kind` | {'str': 8480} |
| `memAvailableKb` | {'int': 8480} |
| `memTotalKb` | {'int': 8480} |
| `otherPssKb` | {'int': 8480} |
| `processes` | {'int': 8480} |
| `pssFallbackProcesses` | {'int': 8480} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
