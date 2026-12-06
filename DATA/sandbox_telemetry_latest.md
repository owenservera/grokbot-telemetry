# sandbox_telemetry_parse — 2026-12-06 22:29:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1966096 lines=4357
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4345 |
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
| `chromeBrowserPssKb` | {'int': 4345} |
| `chromeGpuPssKb` | {'int': 4345} |
| `chromeOtherPssKb` | {'int': 4345} |
| `chromeProcesses` | {'int': 4345} |
| `chromeProfiles` | {'int': 4345} |
| `chromeRendererMaxPssKb` | {'int': 4345} |
| `chromeRendererPssKb` | {'int': 4345} |
| `chromeRenderers` | {'int': 4345} |
| `chromeTabs` | {'int': 4345} |
| `chromeTabsProbedProfiles` | {'int': 4345} |
| `chromeUtilityPssKb` | {'int': 4345} |
| `desktopPssKb` | {'int': 4345} |
| `hostPssKb` | {'int': 4345} |
| `kind` | {'str': 4345} |
| `memAvailableKb` | {'int': 4345} |
| `memTotalKb` | {'int': 4345} |
| `otherPssKb` | {'int': 4345} |
| `processes` | {'int': 4345} |
| `pssFallbackProcesses` | {'int': 4345} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
