# sandbox_telemetry_parse — 2026-12-09 23:28:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3435548 lines=7607
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7591 |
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
| `chromeBrowserPssKb` | {'int': 7591} |
| `chromeGpuPssKb` | {'int': 7591} |
| `chromeOtherPssKb` | {'int': 7591} |
| `chromeProcesses` | {'int': 7591} |
| `chromeProfiles` | {'int': 7591} |
| `chromeRendererMaxPssKb` | {'int': 7591} |
| `chromeRendererPssKb` | {'int': 7591} |
| `chromeRenderers` | {'int': 7591} |
| `chromeTabs` | {'int': 7591} |
| `chromeTabsProbedProfiles` | {'int': 7591} |
| `chromeUtilityPssKb` | {'int': 7591} |
| `desktopPssKb` | {'int': 7591} |
| `hostPssKb` | {'int': 7591} |
| `kind` | {'str': 7591} |
| `memAvailableKb` | {'int': 7591} |
| `memTotalKb` | {'int': 7591} |
| `otherPssKb` | {'int': 7591} |
| `processes` | {'int': 7591} |
| `pssFallbackProcesses` | {'int': 7591} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
