# sandbox_telemetry_parse — 2026-12-01 22:01:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2486858 lines=5505
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5495 |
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
| `chromeBrowserPssKb` | {'int': 5495} |
| `chromeGpuPssKb` | {'int': 5495} |
| `chromeOtherPssKb` | {'int': 5495} |
| `chromeProcesses` | {'int': 5495} |
| `chromeProfiles` | {'int': 5495} |
| `chromeRendererMaxPssKb` | {'int': 5495} |
| `chromeRendererPssKb` | {'int': 5495} |
| `chromeRenderers` | {'int': 5495} |
| `chromeTabs` | {'int': 5495} |
| `chromeTabsProbedProfiles` | {'int': 5495} |
| `chromeUtilityPssKb` | {'int': 5495} |
| `desktopPssKb` | {'int': 5495} |
| `hostPssKb` | {'int': 5495} |
| `kind` | {'str': 5495} |
| `memAvailableKb` | {'int': 5495} |
| `memTotalKb` | {'int': 5495} |
| `otherPssKb` | {'int': 5495} |
| `processes` | {'int': 5495} |
| `pssFallbackProcesses` | {'int': 5495} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
