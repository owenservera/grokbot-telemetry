# sandbox_telemetry_parse — 2026-12-08 06:36:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2632186 lines=5828
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5816 |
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
| `chromeBrowserPssKb` | {'int': 5816} |
| `chromeGpuPssKb` | {'int': 5816} |
| `chromeOtherPssKb` | {'int': 5816} |
| `chromeProcesses` | {'int': 5816} |
| `chromeProfiles` | {'int': 5816} |
| `chromeRendererMaxPssKb` | {'int': 5816} |
| `chromeRendererPssKb` | {'int': 5816} |
| `chromeRenderers` | {'int': 5816} |
| `chromeTabs` | {'int': 5816} |
| `chromeTabsProbedProfiles` | {'int': 5816} |
| `chromeUtilityPssKb` | {'int': 5816} |
| `desktopPssKb` | {'int': 5816} |
| `hostPssKb` | {'int': 5816} |
| `kind` | {'str': 5816} |
| `memAvailableKb` | {'int': 5816} |
| `memTotalKb` | {'int': 5816} |
| `otherPssKb` | {'int': 5816} |
| `processes` | {'int': 5816} |
| `pssFallbackProcesses` | {'int': 5816} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
