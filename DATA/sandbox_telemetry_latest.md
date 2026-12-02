# sandbox_telemetry_parse — 2026-12-02 11:35:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2752294 lines=6092
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6082 |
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
| `chromeBrowserPssKb` | {'int': 6082} |
| `chromeGpuPssKb` | {'int': 6082} |
| `chromeOtherPssKb` | {'int': 6082} |
| `chromeProcesses` | {'int': 6082} |
| `chromeProfiles` | {'int': 6082} |
| `chromeRendererMaxPssKb` | {'int': 6082} |
| `chromeRendererPssKb` | {'int': 6082} |
| `chromeRenderers` | {'int': 6082} |
| `chromeTabs` | {'int': 6082} |
| `chromeTabsProbedProfiles` | {'int': 6082} |
| `chromeUtilityPssKb` | {'int': 6082} |
| `desktopPssKb` | {'int': 6082} |
| `hostPssKb` | {'int': 6082} |
| `kind` | {'str': 6082} |
| `memAvailableKb` | {'int': 6082} |
| `memTotalKb` | {'int': 6082} |
| `otherPssKb` | {'int': 6082} |
| `processes` | {'int': 6082} |
| `pssFallbackProcesses` | {'int': 6082} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
