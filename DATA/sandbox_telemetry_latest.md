# sandbox_telemetry_parse — 2026-11-30 18:13:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1975706 lines=4373
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4365 |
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
| `chromeBrowserPssKb` | {'int': 4365} |
| `chromeGpuPssKb` | {'int': 4365} |
| `chromeOtherPssKb` | {'int': 4365} |
| `chromeProcesses` | {'int': 4365} |
| `chromeProfiles` | {'int': 4365} |
| `chromeRendererMaxPssKb` | {'int': 4365} |
| `chromeRendererPssKb` | {'int': 4365} |
| `chromeRenderers` | {'int': 4365} |
| `chromeTabs` | {'int': 4365} |
| `chromeTabsProbedProfiles` | {'int': 4365} |
| `chromeUtilityPssKb` | {'int': 4365} |
| `desktopPssKb` | {'int': 4365} |
| `hostPssKb` | {'int': 4365} |
| `kind` | {'str': 4365} |
| `memAvailableKb` | {'int': 4365} |
| `memTotalKb` | {'int': 4365} |
| `otherPssKb` | {'int': 4365} |
| `processes` | {'int': 4365} |
| `pssFallbackProcesses` | {'int': 4365} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
