# sandbox_telemetry_parse — 2026-12-07 09:41:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2188872 lines=4849
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4837 |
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
| `chromeBrowserPssKb` | {'int': 4837} |
| `chromeGpuPssKb` | {'int': 4837} |
| `chromeOtherPssKb` | {'int': 4837} |
| `chromeProcesses` | {'int': 4837} |
| `chromeProfiles` | {'int': 4837} |
| `chromeRendererMaxPssKb` | {'int': 4837} |
| `chromeRendererPssKb` | {'int': 4837} |
| `chromeRenderers` | {'int': 4837} |
| `chromeTabs` | {'int': 4837} |
| `chromeTabsProbedProfiles` | {'int': 4837} |
| `chromeUtilityPssKb` | {'int': 4837} |
| `desktopPssKb` | {'int': 4837} |
| `hostPssKb` | {'int': 4837} |
| `kind` | {'str': 4837} |
| `memAvailableKb` | {'int': 4837} |
| `memTotalKb` | {'int': 4837} |
| `otherPssKb` | {'int': 4837} |
| `processes` | {'int': 4837} |
| `pssFallbackProcesses` | {'int': 4837} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
