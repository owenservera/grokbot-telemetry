# sandbox_telemetry_parse — 2026-12-08 00:01:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2482785 lines=5498
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5486 |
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
| `chromeBrowserPssKb` | {'int': 5486} |
| `chromeGpuPssKb` | {'int': 5486} |
| `chromeOtherPssKb` | {'int': 5486} |
| `chromeProcesses` | {'int': 5486} |
| `chromeProfiles` | {'int': 5486} |
| `chromeRendererMaxPssKb` | {'int': 5486} |
| `chromeRendererPssKb` | {'int': 5486} |
| `chromeRenderers` | {'int': 5486} |
| `chromeTabs` | {'int': 5486} |
| `chromeTabsProbedProfiles` | {'int': 5486} |
| `chromeUtilityPssKb` | {'int': 5486} |
| `desktopPssKb` | {'int': 5486} |
| `hostPssKb` | {'int': 5486} |
| `kind` | {'str': 5486} |
| `memAvailableKb` | {'int': 5486} |
| `memTotalKb` | {'int': 5486} |
| `otherPssKb` | {'int': 5486} |
| `processes` | {'int': 5486} |
| `pssFallbackProcesses` | {'int': 5486} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
