# sandbox_telemetry_parse — 2026-12-04 15:32:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=942596 lines=2094
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2082 |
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
| `chromeBrowserPssKb` | {'int': 2082} |
| `chromeGpuPssKb` | {'int': 2082} |
| `chromeOtherPssKb` | {'int': 2082} |
| `chromeProcesses` | {'int': 2082} |
| `chromeProfiles` | {'int': 2082} |
| `chromeRendererMaxPssKb` | {'int': 2082} |
| `chromeRendererPssKb` | {'int': 2082} |
| `chromeRenderers` | {'int': 2082} |
| `chromeTabs` | {'int': 2082} |
| `chromeTabsProbedProfiles` | {'int': 2082} |
| `chromeUtilityPssKb` | {'int': 2082} |
| `desktopPssKb` | {'int': 2082} |
| `hostPssKb` | {'int': 2082} |
| `kind` | {'str': 2082} |
| `memAvailableKb` | {'int': 2082} |
| `memTotalKb` | {'int': 2082} |
| `otherPssKb` | {'int': 2082} |
| `processes` | {'int': 2082} |
| `pssFallbackProcesses` | {'int': 2082} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
