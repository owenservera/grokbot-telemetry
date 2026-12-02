# sandbox_telemetry_parse — 2026-12-02 19:02:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=78605 lines=182
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 172 |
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
| `chromeBrowserPssKb` | {'int': 172} |
| `chromeGpuPssKb` | {'int': 172} |
| `chromeOtherPssKb` | {'int': 172} |
| `chromeProcesses` | {'int': 172} |
| `chromeProfiles` | {'int': 172} |
| `chromeRendererMaxPssKb` | {'int': 172} |
| `chromeRendererPssKb` | {'int': 172} |
| `chromeRenderers` | {'int': 172} |
| `chromeTabs` | {'int': 172} |
| `chromeTabsProbedProfiles` | {'int': 172} |
| `chromeUtilityPssKb` | {'int': 172} |
| `desktopPssKb` | {'int': 172} |
| `hostPssKb` | {'int': 172} |
| `kind` | {'str': 172} |
| `memAvailableKb` | {'int': 172} |
| `memTotalKb` | {'int': 172} |
| `otherPssKb` | {'int': 172} |
| `processes` | {'int': 172} |
| `pssFallbackProcesses` | {'int': 172} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
