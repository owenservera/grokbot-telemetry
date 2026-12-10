# sandbox_telemetry_parse — 2026-12-10 12:01:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3698475 lines=8188
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8172 |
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
| `chromeBrowserPssKb` | {'int': 8172} |
| `chromeGpuPssKb` | {'int': 8172} |
| `chromeOtherPssKb` | {'int': 8172} |
| `chromeProcesses` | {'int': 8172} |
| `chromeProfiles` | {'int': 8172} |
| `chromeRendererMaxPssKb` | {'int': 8172} |
| `chromeRendererPssKb` | {'int': 8172} |
| `chromeRenderers` | {'int': 8172} |
| `chromeTabs` | {'int': 8172} |
| `chromeTabsProbedProfiles` | {'int': 8172} |
| `chromeUtilityPssKb` | {'int': 8172} |
| `desktopPssKb` | {'int': 8172} |
| `hostPssKb` | {'int': 8172} |
| `kind` | {'str': 8172} |
| `memAvailableKb` | {'int': 8172} |
| `memTotalKb` | {'int': 8172} |
| `otherPssKb` | {'int': 8172} |
| `processes` | {'int': 8172} |
| `pssFallbackProcesses` | {'int': 8172} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
