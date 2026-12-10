# sandbox_telemetry_parse — 2026-12-10 17:41:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3812753 lines=8442
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8424 |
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
| `chromeBrowserPssKb` | {'int': 8424} |
| `chromeGpuPssKb` | {'int': 8424} |
| `chromeOtherPssKb` | {'int': 8424} |
| `chromeProcesses` | {'int': 8424} |
| `chromeProfiles` | {'int': 8424} |
| `chromeRendererMaxPssKb` | {'int': 8424} |
| `chromeRendererPssKb` | {'int': 8424} |
| `chromeRenderers` | {'int': 8424} |
| `chromeTabs` | {'int': 8424} |
| `chromeTabsProbedProfiles` | {'int': 8424} |
| `chromeUtilityPssKb` | {'int': 8424} |
| `desktopPssKb` | {'int': 8424} |
| `hostPssKb` | {'int': 8424} |
| `kind` | {'str': 8424} |
| `memAvailableKb` | {'int': 8424} |
| `memTotalKb` | {'int': 8424} |
| `otherPssKb` | {'int': 8424} |
| `processes` | {'int': 8424} |
| `pssFallbackProcesses` | {'int': 8424} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
