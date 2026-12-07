# sandbox_telemetry_parse — 2026-12-08 00:00:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2482332 lines=5497
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5485 |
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
| `chromeBrowserPssKb` | {'int': 5485} |
| `chromeGpuPssKb` | {'int': 5485} |
| `chromeOtherPssKb` | {'int': 5485} |
| `chromeProcesses` | {'int': 5485} |
| `chromeProfiles` | {'int': 5485} |
| `chromeRendererMaxPssKb` | {'int': 5485} |
| `chromeRendererPssKb` | {'int': 5485} |
| `chromeRenderers` | {'int': 5485} |
| `chromeTabs` | {'int': 5485} |
| `chromeTabsProbedProfiles` | {'int': 5485} |
| `chromeUtilityPssKb` | {'int': 5485} |
| `desktopPssKb` | {'int': 5485} |
| `hostPssKb` | {'int': 5485} |
| `kind` | {'str': 5485} |
| `memAvailableKb` | {'int': 5485} |
| `memTotalKb` | {'int': 5485} |
| `otherPssKb` | {'int': 5485} |
| `processes` | {'int': 5485} |
| `pssFallbackProcesses` | {'int': 5485} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
