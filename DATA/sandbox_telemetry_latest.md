# sandbox_telemetry_parse — 2026-12-11 00:22:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3949984 lines=8745
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8727 |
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
| `chromeBrowserPssKb` | {'int': 8727} |
| `chromeGpuPssKb` | {'int': 8727} |
| `chromeOtherPssKb` | {'int': 8727} |
| `chromeProcesses` | {'int': 8727} |
| `chromeProfiles` | {'int': 8727} |
| `chromeRendererMaxPssKb` | {'int': 8727} |
| `chromeRendererPssKb` | {'int': 8727} |
| `chromeRenderers` | {'int': 8727} |
| `chromeTabs` | {'int': 8727} |
| `chromeTabsProbedProfiles` | {'int': 8727} |
| `chromeUtilityPssKb` | {'int': 8727} |
| `desktopPssKb` | {'int': 8727} |
| `hostPssKb` | {'int': 8727} |
| `kind` | {'str': 8727} |
| `memAvailableKb` | {'int': 8727} |
| `memTotalKb` | {'int': 8727} |
| `otherPssKb` | {'int': 8727} |
| `processes` | {'int': 8727} |
| `pssFallbackProcesses` | {'int': 8727} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
