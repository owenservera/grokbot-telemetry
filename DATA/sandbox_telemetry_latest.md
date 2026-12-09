# sandbox_telemetry_parse — 2026-12-09 09:35:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3163376 lines=7004
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6990 |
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
| `chromeBrowserPssKb` | {'int': 6990} |
| `chromeGpuPssKb` | {'int': 6990} |
| `chromeOtherPssKb` | {'int': 6990} |
| `chromeProcesses` | {'int': 6990} |
| `chromeProfiles` | {'int': 6990} |
| `chromeRendererMaxPssKb` | {'int': 6990} |
| `chromeRendererPssKb` | {'int': 6990} |
| `chromeRenderers` | {'int': 6990} |
| `chromeTabs` | {'int': 6990} |
| `chromeTabsProbedProfiles` | {'int': 6990} |
| `chromeUtilityPssKb` | {'int': 6990} |
| `desktopPssKb` | {'int': 6990} |
| `hostPssKb` | {'int': 6990} |
| `kind` | {'str': 6990} |
| `memAvailableKb` | {'int': 6990} |
| `memTotalKb` | {'int': 6990} |
| `otherPssKb` | {'int': 6990} |
| `processes` | {'int': 6990} |
| `pssFallbackProcesses` | {'int': 6990} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
