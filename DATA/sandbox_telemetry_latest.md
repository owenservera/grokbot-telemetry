# sandbox_telemetry_parse — 2026-12-02 01:57:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2561477 lines=5670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5660 |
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
| `chromeBrowserPssKb` | {'int': 5660} |
| `chromeGpuPssKb` | {'int': 5660} |
| `chromeOtherPssKb` | {'int': 5660} |
| `chromeProcesses` | {'int': 5660} |
| `chromeProfiles` | {'int': 5660} |
| `chromeRendererMaxPssKb` | {'int': 5660} |
| `chromeRendererPssKb` | {'int': 5660} |
| `chromeRenderers` | {'int': 5660} |
| `chromeTabs` | {'int': 5660} |
| `chromeTabsProbedProfiles` | {'int': 5660} |
| `chromeUtilityPssKb` | {'int': 5660} |
| `desktopPssKb` | {'int': 5660} |
| `hostPssKb` | {'int': 5660} |
| `kind` | {'str': 5660} |
| `memAvailableKb` | {'int': 5660} |
| `memTotalKb` | {'int': 5660} |
| `otherPssKb` | {'int': 5660} |
| `processes` | {'int': 5660} |
| `pssFallbackProcesses` | {'int': 5660} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
