# sandbox_telemetry_parse — 2026-12-09 00:41:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2988393 lines=6617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6603 |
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
| `chromeBrowserPssKb` | {'int': 6603} |
| `chromeGpuPssKb` | {'int': 6603} |
| `chromeOtherPssKb` | {'int': 6603} |
| `chromeProcesses` | {'int': 6603} |
| `chromeProfiles` | {'int': 6603} |
| `chromeRendererMaxPssKb` | {'int': 6603} |
| `chromeRendererPssKb` | {'int': 6603} |
| `chromeRenderers` | {'int': 6603} |
| `chromeTabs` | {'int': 6603} |
| `chromeTabsProbedProfiles` | {'int': 6603} |
| `chromeUtilityPssKb` | {'int': 6603} |
| `desktopPssKb` | {'int': 6603} |
| `hostPssKb` | {'int': 6603} |
| `kind` | {'str': 6603} |
| `memAvailableKb` | {'int': 6603} |
| `memTotalKb` | {'int': 6603} |
| `otherPssKb` | {'int': 6603} |
| `processes` | {'int': 6603} |
| `pssFallbackProcesses` | {'int': 6603} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
