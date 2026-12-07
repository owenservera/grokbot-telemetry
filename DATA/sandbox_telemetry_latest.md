# sandbox_telemetry_parse — 2026-12-07 22:44:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2454725 lines=5436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5424 |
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
| `chromeBrowserPssKb` | {'int': 5424} |
| `chromeGpuPssKb` | {'int': 5424} |
| `chromeOtherPssKb` | {'int': 5424} |
| `chromeProcesses` | {'int': 5424} |
| `chromeProfiles` | {'int': 5424} |
| `chromeRendererMaxPssKb` | {'int': 5424} |
| `chromeRendererPssKb` | {'int': 5424} |
| `chromeRenderers` | {'int': 5424} |
| `chromeTabs` | {'int': 5424} |
| `chromeTabsProbedProfiles` | {'int': 5424} |
| `chromeUtilityPssKb` | {'int': 5424} |
| `desktopPssKb` | {'int': 5424} |
| `hostPssKb` | {'int': 5424} |
| `kind` | {'str': 5424} |
| `memAvailableKb` | {'int': 5424} |
| `memTotalKb` | {'int': 5424} |
| `otherPssKb` | {'int': 5424} |
| `processes` | {'int': 5424} |
| `pssFallbackProcesses` | {'int': 5424} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
