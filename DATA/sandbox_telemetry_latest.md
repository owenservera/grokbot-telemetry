# sandbox_telemetry_parse — 2026-12-16 23:09:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4117817 lines=8965
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4015 |
| `process_role_sample` | 4015 |
| `store_fuse_start` | 925 |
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
| `chromeBrowserPssKb` | {'int': 4015} |
| `chromeGpuPssKb` | {'int': 4015} |
| `chromeOtherPssKb` | {'int': 4015} |
| `chromeProcesses` | {'int': 4015} |
| `chromeProfiles` | {'int': 4015} |
| `chromeRendererMaxPssKb` | {'int': 4015} |
| `chromeRendererPssKb` | {'int': 4015} |
| `chromeRenderers` | {'int': 4015} |
| `chromeTabs` | {'int': 4015} |
| `chromeTabsProbedProfiles` | {'int': 4015} |
| `chromeUtilityPssKb` | {'int': 4015} |
| `desktopPssKb` | {'int': 4015} |
| `hostPssKb` | {'int': 4015} |
| `kind` | {'str': 4015} |
| `memAvailableKb` | {'int': 4015} |
| `memTotalKb` | {'int': 4015} |
| `otherPssKb` | {'int': 4015} |
| `processes` | {'int': 4015} |
| `pssFallbackProcesses` | {'int': 4015} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4015} |
| `boundedLogPssKb` | {'int': 4015} |
| `boxNodeOtherPssKb` | {'int': 4015} |
| `cookiePersistPssKb` | {'int': 4015} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4015} |
| `execDaemonWindowProcesses` | {'int': 4015} |
| `execDaemonWindowPssKb` | {'int': 4015} |
| `kind` | {'str': 4015} |
| `playwrightServerPssKb` | {'int': 4015} |
| `playwrightWorkerPssKb` | {'int': 4015} |
| `sandHostPssKb` | {'int': 4015} |
| `sessionSyncPssKb` | {'int': 4015} |
| `supervisorPssKb` | {'int': 4015} |
| `uaGovernorPssKb` | {'int': 4015} |
| `unrecognizedNodeProcesses` | {'int': 4015} |
| `unrecognizedNodePssKb` | {'int': 4015} |
| `webBotAuthPssKb` | {'int': 4015} |
| `windowRouterPssKb` | {'int': 4015} |
| `xfcePanelPssKb` | {'int': 4015} |
| `xvfbPssKb` | {'int': 4015} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 925} |
| `kind` | {'str': 925} |
| `source` | {'str': 925} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4015 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
