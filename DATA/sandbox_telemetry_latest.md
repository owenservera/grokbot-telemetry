# sandbox_telemetry_parse — 2026-12-10 11:57:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3696663 lines=8184
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8168 |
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
| `chromeBrowserPssKb` | {'int': 8168} |
| `chromeGpuPssKb` | {'int': 8168} |
| `chromeOtherPssKb` | {'int': 8168} |
| `chromeProcesses` | {'int': 8168} |
| `chromeProfiles` | {'int': 8168} |
| `chromeRendererMaxPssKb` | {'int': 8168} |
| `chromeRendererPssKb` | {'int': 8168} |
| `chromeRenderers` | {'int': 8168} |
| `chromeTabs` | {'int': 8168} |
| `chromeTabsProbedProfiles` | {'int': 8168} |
| `chromeUtilityPssKb` | {'int': 8168} |
| `desktopPssKb` | {'int': 8168} |
| `hostPssKb` | {'int': 8168} |
| `kind` | {'str': 8168} |
| `memAvailableKb` | {'int': 8168} |
| `memTotalKb` | {'int': 8168} |
| `otherPssKb` | {'int': 8168} |
| `processes` | {'int': 8168} |
| `pssFallbackProcesses` | {'int': 8168} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
