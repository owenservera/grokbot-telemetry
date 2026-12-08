# sandbox_telemetry_parse — 2026-12-08 21:11:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2916003 lines=6457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6443 |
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
| `chromeBrowserPssKb` | {'int': 6443} |
| `chromeGpuPssKb` | {'int': 6443} |
| `chromeOtherPssKb` | {'int': 6443} |
| `chromeProcesses` | {'int': 6443} |
| `chromeProfiles` | {'int': 6443} |
| `chromeRendererMaxPssKb` | {'int': 6443} |
| `chromeRendererPssKb` | {'int': 6443} |
| `chromeRenderers` | {'int': 6443} |
| `chromeTabs` | {'int': 6443} |
| `chromeTabsProbedProfiles` | {'int': 6443} |
| `chromeUtilityPssKb` | {'int': 6443} |
| `desktopPssKb` | {'int': 6443} |
| `hostPssKb` | {'int': 6443} |
| `kind` | {'str': 6443} |
| `memAvailableKb` | {'int': 6443} |
| `memTotalKb` | {'int': 6443} |
| `otherPssKb` | {'int': 6443} |
| `processes` | {'int': 6443} |
| `pssFallbackProcesses` | {'int': 6443} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
