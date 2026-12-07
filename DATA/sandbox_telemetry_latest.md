# sandbox_telemetry_parse — 2026-12-07 20:43:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2416223 lines=5351
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5339 |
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
| `chromeBrowserPssKb` | {'int': 5339} |
| `chromeGpuPssKb` | {'int': 5339} |
| `chromeOtherPssKb` | {'int': 5339} |
| `chromeProcesses` | {'int': 5339} |
| `chromeProfiles` | {'int': 5339} |
| `chromeRendererMaxPssKb` | {'int': 5339} |
| `chromeRendererPssKb` | {'int': 5339} |
| `chromeRenderers` | {'int': 5339} |
| `chromeTabs` | {'int': 5339} |
| `chromeTabsProbedProfiles` | {'int': 5339} |
| `chromeUtilityPssKb` | {'int': 5339} |
| `desktopPssKb` | {'int': 5339} |
| `hostPssKb` | {'int': 5339} |
| `kind` | {'str': 5339} |
| `memAvailableKb` | {'int': 5339} |
| `memTotalKb` | {'int': 5339} |
| `otherPssKb` | {'int': 5339} |
| `processes` | {'int': 5339} |
| `pssFallbackProcesses` | {'int': 5339} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
