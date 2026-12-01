# sandbox_telemetry_parse — 2026-12-01 18:38:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2428083 lines=5375
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5365 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5365} |
| `chromeGpuPssKb` | {'int': 5365} |
| `chromeOtherPssKb` | {'int': 5365} |
| `chromeProcesses` | {'int': 5365} |
| `chromeProfiles` | {'int': 5365} |
| `chromeRendererMaxPssKb` | {'int': 5365} |
| `chromeRendererPssKb` | {'int': 5365} |
| `chromeRenderers` | {'int': 5365} |
| `chromeTabs` | {'int': 5365} |
| `chromeTabsProbedProfiles` | {'int': 5365} |
| `chromeUtilityPssKb` | {'int': 5365} |
| `desktopPssKb` | {'int': 5365} |
| `hostPssKb` | {'int': 5365} |
| `kind` | {'str': 5365} |
| `memAvailableKb` | {'int': 5365} |
| `memTotalKb` | {'int': 5365} |
| `otherPssKb` | {'int': 5365} |
| `processes` | {'int': 5365} |
| `pssFallbackProcesses` | {'int': 5365} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
