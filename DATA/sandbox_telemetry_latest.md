# sandbox_telemetry_parse — 2026-12-10 21:33:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3893821 lines=8621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8603 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8603} |
| `chromeGpuPssKb` | {'int': 8603} |
| `chromeOtherPssKb` | {'int': 8603} |
| `chromeProcesses` | {'int': 8603} |
| `chromeProfiles` | {'int': 8603} |
| `chromeRendererMaxPssKb` | {'int': 8603} |
| `chromeRendererPssKb` | {'int': 8603} |
| `chromeRenderers` | {'int': 8603} |
| `chromeTabs` | {'int': 8603} |
| `chromeTabsProbedProfiles` | {'int': 8603} |
| `chromeUtilityPssKb` | {'int': 8603} |
| `desktopPssKb` | {'int': 8603} |
| `hostPssKb` | {'int': 8603} |
| `kind` | {'str': 8603} |
| `memAvailableKb` | {'int': 8603} |
| `memTotalKb` | {'int': 8603} |
| `otherPssKb` | {'int': 8603} |
| `processes` | {'int': 8603} |
| `pssFallbackProcesses` | {'int': 8603} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
