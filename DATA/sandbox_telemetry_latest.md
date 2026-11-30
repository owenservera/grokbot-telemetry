# sandbox_telemetry_parse — 2026-11-30 11:35:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1836305 lines=4065
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4057 |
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
| `chromeBrowserPssKb` | {'int': 4057} |
| `chromeGpuPssKb` | {'int': 4057} |
| `chromeOtherPssKb` | {'int': 4057} |
| `chromeProcesses` | {'int': 4057} |
| `chromeProfiles` | {'int': 4057} |
| `chromeRendererMaxPssKb` | {'int': 4057} |
| `chromeRendererPssKb` | {'int': 4057} |
| `chromeRenderers` | {'int': 4057} |
| `chromeTabs` | {'int': 4057} |
| `chromeTabsProbedProfiles` | {'int': 4057} |
| `chromeUtilityPssKb` | {'int': 4057} |
| `desktopPssKb` | {'int': 4057} |
| `hostPssKb` | {'int': 4057} |
| `kind` | {'str': 4057} |
| `memAvailableKb` | {'int': 4057} |
| `memTotalKb` | {'int': 4057} |
| `otherPssKb` | {'int': 4057} |
| `processes` | {'int': 4057} |
| `pssFallbackProcesses` | {'int': 4057} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
