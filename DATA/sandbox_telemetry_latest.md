# sandbox_telemetry_parse — 2026-11-30 07:57:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1766636 lines=3911
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3903 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3903} |
| `chromeGpuPssKb` | {'int': 3903} |
| `chromeOtherPssKb` | {'int': 3903} |
| `chromeProcesses` | {'int': 3903} |
| `chromeProfiles` | {'int': 3903} |
| `chromeRendererMaxPssKb` | {'int': 3903} |
| `chromeRendererPssKb` | {'int': 3903} |
| `chromeRenderers` | {'int': 3903} |
| `chromeTabs` | {'int': 3903} |
| `chromeTabsProbedProfiles` | {'int': 3903} |
| `chromeUtilityPssKb` | {'int': 3903} |
| `desktopPssKb` | {'int': 3903} |
| `hostPssKb` | {'int': 3903} |
| `kind` | {'str': 3903} |
| `memAvailableKb` | {'int': 3903} |
| `memTotalKb` | {'int': 3903} |
| `otherPssKb` | {'int': 3903} |
| `processes` | {'int': 3903} |
| `pssFallbackProcesses` | {'int': 3903} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
