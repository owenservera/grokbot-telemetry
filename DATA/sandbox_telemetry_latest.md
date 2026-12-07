# sandbox_telemetry_parse — 2026-12-07 01:40:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2029926 lines=4498
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4486 |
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
| `chromeBrowserPssKb` | {'int': 4486} |
| `chromeGpuPssKb` | {'int': 4486} |
| `chromeOtherPssKb` | {'int': 4486} |
| `chromeProcesses` | {'int': 4486} |
| `chromeProfiles` | {'int': 4486} |
| `chromeRendererMaxPssKb` | {'int': 4486} |
| `chromeRendererPssKb` | {'int': 4486} |
| `chromeRenderers` | {'int': 4486} |
| `chromeTabs` | {'int': 4486} |
| `chromeTabsProbedProfiles` | {'int': 4486} |
| `chromeUtilityPssKb` | {'int': 4486} |
| `desktopPssKb` | {'int': 4486} |
| `hostPssKb` | {'int': 4486} |
| `kind` | {'str': 4486} |
| `memAvailableKb` | {'int': 4486} |
| `memTotalKb` | {'int': 4486} |
| `otherPssKb` | {'int': 4486} |
| `processes` | {'int': 4486} |
| `pssFallbackProcesses` | {'int': 4486} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
