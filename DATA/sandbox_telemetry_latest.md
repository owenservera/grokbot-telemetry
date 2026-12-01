# sandbox_telemetry_parse — 2026-12-01 09:13:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2248375 lines=4976
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4968 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4968} |
| `chromeGpuPssKb` | {'int': 4968} |
| `chromeOtherPssKb` | {'int': 4968} |
| `chromeProcesses` | {'int': 4968} |
| `chromeProfiles` | {'int': 4968} |
| `chromeRendererMaxPssKb` | {'int': 4968} |
| `chromeRendererPssKb` | {'int': 4968} |
| `chromeRenderers` | {'int': 4968} |
| `chromeTabs` | {'int': 4968} |
| `chromeTabsProbedProfiles` | {'int': 4968} |
| `chromeUtilityPssKb` | {'int': 4968} |
| `desktopPssKb` | {'int': 4968} |
| `hostPssKb` | {'int': 4968} |
| `kind` | {'str': 4968} |
| `memAvailableKb` | {'int': 4968} |
| `memTotalKb` | {'int': 4968} |
| `otherPssKb` | {'int': 4968} |
| `processes` | {'int': 4968} |
| `pssFallbackProcesses` | {'int': 4968} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
