# sandbox_telemetry_parse — 2026-12-08 19:52:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2892488 lines=6405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6391 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6391} |
| `chromeGpuPssKb` | {'int': 6391} |
| `chromeOtherPssKb` | {'int': 6391} |
| `chromeProcesses` | {'int': 6391} |
| `chromeProfiles` | {'int': 6391} |
| `chromeRendererMaxPssKb` | {'int': 6391} |
| `chromeRendererPssKb` | {'int': 6391} |
| `chromeRenderers` | {'int': 6391} |
| `chromeTabs` | {'int': 6391} |
| `chromeTabsProbedProfiles` | {'int': 6391} |
| `chromeUtilityPssKb` | {'int': 6391} |
| `desktopPssKb` | {'int': 6391} |
| `hostPssKb` | {'int': 6391} |
| `kind` | {'str': 6391} |
| `memAvailableKb` | {'int': 6391} |
| `memTotalKb` | {'int': 6391} |
| `otherPssKb` | {'int': 6391} |
| `processes` | {'int': 6391} |
| `pssFallbackProcesses` | {'int': 6391} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
