# sandbox_telemetry_parse — 2026-12-02 12:37:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2769933 lines=6131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6121 |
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
| `chromeBrowserPssKb` | {'int': 6121} |
| `chromeGpuPssKb` | {'int': 6121} |
| `chromeOtherPssKb` | {'int': 6121} |
| `chromeProcesses` | {'int': 6121} |
| `chromeProfiles` | {'int': 6121} |
| `chromeRendererMaxPssKb` | {'int': 6121} |
| `chromeRendererPssKb` | {'int': 6121} |
| `chromeRenderers` | {'int': 6121} |
| `chromeTabs` | {'int': 6121} |
| `chromeTabsProbedProfiles` | {'int': 6121} |
| `chromeUtilityPssKb` | {'int': 6121} |
| `desktopPssKb` | {'int': 6121} |
| `hostPssKb` | {'int': 6121} |
| `kind` | {'str': 6121} |
| `memAvailableKb` | {'int': 6121} |
| `memTotalKb` | {'int': 6121} |
| `otherPssKb` | {'int': 6121} |
| `processes` | {'int': 6121} |
| `pssFallbackProcesses` | {'int': 6121} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
