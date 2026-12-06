# sandbox_telemetry_parse — 2026-12-06 15:52:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1830338 lines=4057
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4045 |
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
| `chromeBrowserPssKb` | {'int': 4045} |
| `chromeGpuPssKb` | {'int': 4045} |
| `chromeOtherPssKb` | {'int': 4045} |
| `chromeProcesses` | {'int': 4045} |
| `chromeProfiles` | {'int': 4045} |
| `chromeRendererMaxPssKb` | {'int': 4045} |
| `chromeRendererPssKb` | {'int': 4045} |
| `chromeRenderers` | {'int': 4045} |
| `chromeTabs` | {'int': 4045} |
| `chromeTabsProbedProfiles` | {'int': 4045} |
| `chromeUtilityPssKb` | {'int': 4045} |
| `desktopPssKb` | {'int': 4045} |
| `hostPssKb` | {'int': 4045} |
| `kind` | {'str': 4045} |
| `memAvailableKb` | {'int': 4045} |
| `memTotalKb` | {'int': 4045} |
| `otherPssKb` | {'int': 4045} |
| `processes` | {'int': 4045} |
| `pssFallbackProcesses` | {'int': 4045} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
