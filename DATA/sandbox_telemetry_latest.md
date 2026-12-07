# sandbox_telemetry_parse — 2026-12-07 18:11:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2370923 lines=5251
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5239 |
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
| `chromeBrowserPssKb` | {'int': 5239} |
| `chromeGpuPssKb` | {'int': 5239} |
| `chromeOtherPssKb` | {'int': 5239} |
| `chromeProcesses` | {'int': 5239} |
| `chromeProfiles` | {'int': 5239} |
| `chromeRendererMaxPssKb` | {'int': 5239} |
| `chromeRendererPssKb` | {'int': 5239} |
| `chromeRenderers` | {'int': 5239} |
| `chromeTabs` | {'int': 5239} |
| `chromeTabsProbedProfiles` | {'int': 5239} |
| `chromeUtilityPssKb` | {'int': 5239} |
| `desktopPssKb` | {'int': 5239} |
| `hostPssKb` | {'int': 5239} |
| `kind` | {'str': 5239} |
| `memAvailableKb` | {'int': 5239} |
| `memTotalKb` | {'int': 5239} |
| `otherPssKb` | {'int': 5239} |
| `processes` | {'int': 5239} |
| `pssFallbackProcesses` | {'int': 5239} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
