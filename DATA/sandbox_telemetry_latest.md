# sandbox_telemetry_parse — 2026-12-07 06:01:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2111422 lines=4678
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4666 |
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
| `chromeBrowserPssKb` | {'int': 4666} |
| `chromeGpuPssKb` | {'int': 4666} |
| `chromeOtherPssKb` | {'int': 4666} |
| `chromeProcesses` | {'int': 4666} |
| `chromeProfiles` | {'int': 4666} |
| `chromeRendererMaxPssKb` | {'int': 4666} |
| `chromeRendererPssKb` | {'int': 4666} |
| `chromeRenderers` | {'int': 4666} |
| `chromeTabs` | {'int': 4666} |
| `chromeTabsProbedProfiles` | {'int': 4666} |
| `chromeUtilityPssKb` | {'int': 4666} |
| `desktopPssKb` | {'int': 4666} |
| `hostPssKb` | {'int': 4666} |
| `kind` | {'str': 4666} |
| `memAvailableKb` | {'int': 4666} |
| `memTotalKb` | {'int': 4666} |
| `otherPssKb` | {'int': 4666} |
| `processes` | {'int': 4666} |
| `pssFallbackProcesses` | {'int': 4666} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
