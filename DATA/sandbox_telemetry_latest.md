# sandbox_telemetry_parse — 2026-12-10 23:57:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3940473 lines=8724
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8706 |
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
| `chromeBrowserPssKb` | {'int': 8706} |
| `chromeGpuPssKb` | {'int': 8706} |
| `chromeOtherPssKb` | {'int': 8706} |
| `chromeProcesses` | {'int': 8706} |
| `chromeProfiles` | {'int': 8706} |
| `chromeRendererMaxPssKb` | {'int': 8706} |
| `chromeRendererPssKb` | {'int': 8706} |
| `chromeRenderers` | {'int': 8706} |
| `chromeTabs` | {'int': 8706} |
| `chromeTabsProbedProfiles` | {'int': 8706} |
| `chromeUtilityPssKb` | {'int': 8706} |
| `desktopPssKb` | {'int': 8706} |
| `hostPssKb` | {'int': 8706} |
| `kind` | {'str': 8706} |
| `memAvailableKb` | {'int': 8706} |
| `memTotalKb` | {'int': 8706} |
| `otherPssKb` | {'int': 8706} |
| `processes` | {'int': 8706} |
| `pssFallbackProcesses` | {'int': 8706} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
