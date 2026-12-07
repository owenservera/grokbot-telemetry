# sandbox_telemetry_parse — 2026-12-07 11:42:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2237796 lines=4957
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4945 |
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
| `chromeBrowserPssKb` | {'int': 4945} |
| `chromeGpuPssKb` | {'int': 4945} |
| `chromeOtherPssKb` | {'int': 4945} |
| `chromeProcesses` | {'int': 4945} |
| `chromeProfiles` | {'int': 4945} |
| `chromeRendererMaxPssKb` | {'int': 4945} |
| `chromeRendererPssKb` | {'int': 4945} |
| `chromeRenderers` | {'int': 4945} |
| `chromeTabs` | {'int': 4945} |
| `chromeTabsProbedProfiles` | {'int': 4945} |
| `chromeUtilityPssKb` | {'int': 4945} |
| `desktopPssKb` | {'int': 4945} |
| `hostPssKb` | {'int': 4945} |
| `kind` | {'str': 4945} |
| `memAvailableKb` | {'int': 4945} |
| `memTotalKb` | {'int': 4945} |
| `otherPssKb` | {'int': 4945} |
| `processes` | {'int': 4945} |
| `pssFallbackProcesses` | {'int': 4945} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
