# sandbox_telemetry_parse — 2026-12-10 15:45:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3774113 lines=8355
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8339 |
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
| `chromeBrowserPssKb` | {'int': 8339} |
| `chromeGpuPssKb` | {'int': 8339} |
| `chromeOtherPssKb` | {'int': 8339} |
| `chromeProcesses` | {'int': 8339} |
| `chromeProfiles` | {'int': 8339} |
| `chromeRendererMaxPssKb` | {'int': 8339} |
| `chromeRendererPssKb` | {'int': 8339} |
| `chromeRenderers` | {'int': 8339} |
| `chromeTabs` | {'int': 8339} |
| `chromeTabsProbedProfiles` | {'int': 8339} |
| `chromeUtilityPssKb` | {'int': 8339} |
| `desktopPssKb` | {'int': 8339} |
| `hostPssKb` | {'int': 8339} |
| `kind` | {'str': 8339} |
| `memAvailableKb` | {'int': 8339} |
| `memTotalKb` | {'int': 8339} |
| `otherPssKb` | {'int': 8339} |
| `processes` | {'int': 8339} |
| `pssFallbackProcesses` | {'int': 8339} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
