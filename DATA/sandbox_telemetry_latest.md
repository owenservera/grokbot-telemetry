# sandbox_telemetry_parse — 2026-12-02 06:58:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2660501 lines=5889
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5879 |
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
| `chromeBrowserPssKb` | {'int': 5879} |
| `chromeGpuPssKb` | {'int': 5879} |
| `chromeOtherPssKb` | {'int': 5879} |
| `chromeProcesses` | {'int': 5879} |
| `chromeProfiles` | {'int': 5879} |
| `chromeRendererMaxPssKb` | {'int': 5879} |
| `chromeRendererPssKb` | {'int': 5879} |
| `chromeRenderers` | {'int': 5879} |
| `chromeTabs` | {'int': 5879} |
| `chromeTabsProbedProfiles` | {'int': 5879} |
| `chromeUtilityPssKb` | {'int': 5879} |
| `desktopPssKb` | {'int': 5879} |
| `hostPssKb` | {'int': 5879} |
| `kind` | {'str': 5879} |
| `memAvailableKb` | {'int': 5879} |
| `memTotalKb` | {'int': 5879} |
| `otherPssKb` | {'int': 5879} |
| `processes` | {'int': 5879} |
| `pssFallbackProcesses` | {'int': 5879} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
