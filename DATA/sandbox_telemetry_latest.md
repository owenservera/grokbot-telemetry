# sandbox_telemetry_parse — 2026-12-07 17:17:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2352803 lines=5211
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5199 |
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
| `chromeBrowserPssKb` | {'int': 5199} |
| `chromeGpuPssKb` | {'int': 5199} |
| `chromeOtherPssKb` | {'int': 5199} |
| `chromeProcesses` | {'int': 5199} |
| `chromeProfiles` | {'int': 5199} |
| `chromeRendererMaxPssKb` | {'int': 5199} |
| `chromeRendererPssKb` | {'int': 5199} |
| `chromeRenderers` | {'int': 5199} |
| `chromeTabs` | {'int': 5199} |
| `chromeTabsProbedProfiles` | {'int': 5199} |
| `chromeUtilityPssKb` | {'int': 5199} |
| `desktopPssKb` | {'int': 5199} |
| `hostPssKb` | {'int': 5199} |
| `kind` | {'str': 5199} |
| `memAvailableKb` | {'int': 5199} |
| `memTotalKb` | {'int': 5199} |
| `otherPssKb` | {'int': 5199} |
| `processes` | {'int': 5199} |
| `pssFallbackProcesses` | {'int': 5199} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
