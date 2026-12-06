# sandbox_telemetry_parse — 2026-12-06 14:28:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1804554 lines=4000
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3988 |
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
| `chromeBrowserPssKb` | {'int': 3988} |
| `chromeGpuPssKb` | {'int': 3988} |
| `chromeOtherPssKb` | {'int': 3988} |
| `chromeProcesses` | {'int': 3988} |
| `chromeProfiles` | {'int': 3988} |
| `chromeRendererMaxPssKb` | {'int': 3988} |
| `chromeRendererPssKb` | {'int': 3988} |
| `chromeRenderers` | {'int': 3988} |
| `chromeTabs` | {'int': 3988} |
| `chromeTabsProbedProfiles` | {'int': 3988} |
| `chromeUtilityPssKb` | {'int': 3988} |
| `desktopPssKb` | {'int': 3988} |
| `hostPssKb` | {'int': 3988} |
| `kind` | {'str': 3988} |
| `memAvailableKb` | {'int': 3988} |
| `memTotalKb` | {'int': 3988} |
| `otherPssKb` | {'int': 3988} |
| `processes` | {'int': 3988} |
| `pssFallbackProcesses` | {'int': 3988} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
