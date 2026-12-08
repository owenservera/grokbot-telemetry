# sandbox_telemetry_parse — 2026-12-08 11:51:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2741206 lines=6069
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6057 |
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
| `chromeBrowserPssKb` | {'int': 6057} |
| `chromeGpuPssKb` | {'int': 6057} |
| `chromeOtherPssKb` | {'int': 6057} |
| `chromeProcesses` | {'int': 6057} |
| `chromeProfiles` | {'int': 6057} |
| `chromeRendererMaxPssKb` | {'int': 6057} |
| `chromeRendererPssKb` | {'int': 6057} |
| `chromeRenderers` | {'int': 6057} |
| `chromeTabs` | {'int': 6057} |
| `chromeTabsProbedProfiles` | {'int': 6057} |
| `chromeUtilityPssKb` | {'int': 6057} |
| `desktopPssKb` | {'int': 6057} |
| `hostPssKb` | {'int': 6057} |
| `kind` | {'str': 6057} |
| `memAvailableKb` | {'int': 6057} |
| `memTotalKb` | {'int': 6057} |
| `otherPssKb` | {'int': 6057} |
| `processes` | {'int': 6057} |
| `pssFallbackProcesses` | {'int': 6057} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
