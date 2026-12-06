# sandbox_telemetry_parse — 2026-12-06 21:04:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1939415 lines=4298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4286 |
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
| `chromeBrowserPssKb` | {'int': 4286} |
| `chromeGpuPssKb` | {'int': 4286} |
| `chromeOtherPssKb` | {'int': 4286} |
| `chromeProcesses` | {'int': 4286} |
| `chromeProfiles` | {'int': 4286} |
| `chromeRendererMaxPssKb` | {'int': 4286} |
| `chromeRendererPssKb` | {'int': 4286} |
| `chromeRenderers` | {'int': 4286} |
| `chromeTabs` | {'int': 4286} |
| `chromeTabsProbedProfiles` | {'int': 4286} |
| `chromeUtilityPssKb` | {'int': 4286} |
| `desktopPssKb` | {'int': 4286} |
| `hostPssKb` | {'int': 4286} |
| `kind` | {'str': 4286} |
| `memAvailableKb` | {'int': 4286} |
| `memTotalKb` | {'int': 4286} |
| `otherPssKb` | {'int': 4286} |
| `processes` | {'int': 4286} |
| `pssFallbackProcesses` | {'int': 4286} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
