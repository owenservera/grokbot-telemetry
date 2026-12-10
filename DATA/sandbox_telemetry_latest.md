# sandbox_telemetry_parse — 2026-12-10 18:00:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3817280 lines=8452
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8434 |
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
| `chromeBrowserPssKb` | {'int': 8434} |
| `chromeGpuPssKb` | {'int': 8434} |
| `chromeOtherPssKb` | {'int': 8434} |
| `chromeProcesses` | {'int': 8434} |
| `chromeProfiles` | {'int': 8434} |
| `chromeRendererMaxPssKb` | {'int': 8434} |
| `chromeRendererPssKb` | {'int': 8434} |
| `chromeRenderers` | {'int': 8434} |
| `chromeTabs` | {'int': 8434} |
| `chromeTabsProbedProfiles` | {'int': 8434} |
| `chromeUtilityPssKb` | {'int': 8434} |
| `desktopPssKb` | {'int': 8434} |
| `hostPssKb` | {'int': 8434} |
| `kind` | {'str': 8434} |
| `memAvailableKb` | {'int': 8434} |
| `memTotalKb` | {'int': 8434} |
| `otherPssKb` | {'int': 8434} |
| `processes` | {'int': 8434} |
| `pssFallbackProcesses` | {'int': 8434} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
