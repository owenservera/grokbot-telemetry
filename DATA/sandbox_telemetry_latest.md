# sandbox_telemetry_parse — 2026-12-01 00:05:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2081065 lines=4606
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4598 |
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
| `chromeBrowserPssKb` | {'int': 4598} |
| `chromeGpuPssKb` | {'int': 4598} |
| `chromeOtherPssKb` | {'int': 4598} |
| `chromeProcesses` | {'int': 4598} |
| `chromeProfiles` | {'int': 4598} |
| `chromeRendererMaxPssKb` | {'int': 4598} |
| `chromeRendererPssKb` | {'int': 4598} |
| `chromeRenderers` | {'int': 4598} |
| `chromeTabs` | {'int': 4598} |
| `chromeTabsProbedProfiles` | {'int': 4598} |
| `chromeUtilityPssKb` | {'int': 4598} |
| `desktopPssKb` | {'int': 4598} |
| `hostPssKb` | {'int': 4598} |
| `kind` | {'str': 4598} |
| `memAvailableKb` | {'int': 4598} |
| `memTotalKb` | {'int': 4598} |
| `otherPssKb` | {'int': 4598} |
| `processes` | {'int': 4598} |
| `pssFallbackProcesses` | {'int': 4598} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
