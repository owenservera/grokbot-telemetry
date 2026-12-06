# sandbox_telemetry_parse — 2026-12-06 23:49:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1995515 lines=4422
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4410 |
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
| `chromeBrowserPssKb` | {'int': 4410} |
| `chromeGpuPssKb` | {'int': 4410} |
| `chromeOtherPssKb` | {'int': 4410} |
| `chromeProcesses` | {'int': 4410} |
| `chromeProfiles` | {'int': 4410} |
| `chromeRendererMaxPssKb` | {'int': 4410} |
| `chromeRendererPssKb` | {'int': 4410} |
| `chromeRenderers` | {'int': 4410} |
| `chromeTabs` | {'int': 4410} |
| `chromeTabsProbedProfiles` | {'int': 4410} |
| `chromeUtilityPssKb` | {'int': 4410} |
| `desktopPssKb` | {'int': 4410} |
| `hostPssKb` | {'int': 4410} |
| `kind` | {'str': 4410} |
| `memAvailableKb` | {'int': 4410} |
| `memTotalKb` | {'int': 4410} |
| `otherPssKb` | {'int': 4410} |
| `processes` | {'int': 4410} |
| `pssFallbackProcesses` | {'int': 4410} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
