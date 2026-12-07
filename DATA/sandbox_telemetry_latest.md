# sandbox_telemetry_parse — 2026-12-07 07:21:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2139042 lines=4739
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4727 |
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
| `chromeBrowserPssKb` | {'int': 4727} |
| `chromeGpuPssKb` | {'int': 4727} |
| `chromeOtherPssKb` | {'int': 4727} |
| `chromeProcesses` | {'int': 4727} |
| `chromeProfiles` | {'int': 4727} |
| `chromeRendererMaxPssKb` | {'int': 4727} |
| `chromeRendererPssKb` | {'int': 4727} |
| `chromeRenderers` | {'int': 4727} |
| `chromeTabs` | {'int': 4727} |
| `chromeTabsProbedProfiles` | {'int': 4727} |
| `chromeUtilityPssKb` | {'int': 4727} |
| `desktopPssKb` | {'int': 4727} |
| `hostPssKb` | {'int': 4727} |
| `kind` | {'str': 4727} |
| `memAvailableKb` | {'int': 4727} |
| `memTotalKb` | {'int': 4727} |
| `otherPssKb` | {'int': 4727} |
| `processes` | {'int': 4727} |
| `pssFallbackProcesses` | {'int': 4727} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
