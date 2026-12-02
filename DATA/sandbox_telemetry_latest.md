# sandbox_telemetry_parse — 2026-12-02 10:39:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2736470 lines=6057
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6047 |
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
| `chromeBrowserPssKb` | {'int': 6047} |
| `chromeGpuPssKb` | {'int': 6047} |
| `chromeOtherPssKb` | {'int': 6047} |
| `chromeProcesses` | {'int': 6047} |
| `chromeProfiles` | {'int': 6047} |
| `chromeRendererMaxPssKb` | {'int': 6047} |
| `chromeRendererPssKb` | {'int': 6047} |
| `chromeRenderers` | {'int': 6047} |
| `chromeTabs` | {'int': 6047} |
| `chromeTabsProbedProfiles` | {'int': 6047} |
| `chromeUtilityPssKb` | {'int': 6047} |
| `desktopPssKb` | {'int': 6047} |
| `hostPssKb` | {'int': 6047} |
| `kind` | {'str': 6047} |
| `memAvailableKb` | {'int': 6047} |
| `memTotalKb` | {'int': 6047} |
| `otherPssKb` | {'int': 6047} |
| `processes` | {'int': 6047} |
| `pssFallbackProcesses` | {'int': 6047} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
