# sandbox_telemetry_parse — 2026-12-06 20:22:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1925395 lines=4267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4255 |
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
| `chromeBrowserPssKb` | {'int': 4255} |
| `chromeGpuPssKb` | {'int': 4255} |
| `chromeOtherPssKb` | {'int': 4255} |
| `chromeProcesses` | {'int': 4255} |
| `chromeProfiles` | {'int': 4255} |
| `chromeRendererMaxPssKb` | {'int': 4255} |
| `chromeRendererPssKb` | {'int': 4255} |
| `chromeRenderers` | {'int': 4255} |
| `chromeTabs` | {'int': 4255} |
| `chromeTabsProbedProfiles` | {'int': 4255} |
| `chromeUtilityPssKb` | {'int': 4255} |
| `desktopPssKb` | {'int': 4255} |
| `hostPssKb` | {'int': 4255} |
| `kind` | {'str': 4255} |
| `memAvailableKb` | {'int': 4255} |
| `memTotalKb` | {'int': 4255} |
| `otherPssKb` | {'int': 4255} |
| `processes` | {'int': 4255} |
| `pssFallbackProcesses` | {'int': 4255} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
