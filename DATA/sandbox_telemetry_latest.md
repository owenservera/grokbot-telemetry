# sandbox_telemetry_parse — 2026-12-16 14:16:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3701117 lines=8083
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3608 |
| `process_role_sample` | 3608 |
| `store_fuse_start` | 857 |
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
| `chromeBrowserPssKb` | {'int': 3608} |
| `chromeGpuPssKb` | {'int': 3608} |
| `chromeOtherPssKb` | {'int': 3608} |
| `chromeProcesses` | {'int': 3608} |
| `chromeProfiles` | {'int': 3608} |
| `chromeRendererMaxPssKb` | {'int': 3608} |
| `chromeRendererPssKb` | {'int': 3608} |
| `chromeRenderers` | {'int': 3608} |
| `chromeTabs` | {'int': 3608} |
| `chromeTabsProbedProfiles` | {'int': 3608} |
| `chromeUtilityPssKb` | {'int': 3608} |
| `desktopPssKb` | {'int': 3608} |
| `hostPssKb` | {'int': 3608} |
| `kind` | {'str': 3608} |
| `memAvailableKb` | {'int': 3608} |
| `memTotalKb` | {'int': 3608} |
| `otherPssKb` | {'int': 3608} |
| `processes` | {'int': 3608} |
| `pssFallbackProcesses` | {'int': 3608} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3608} |
| `boundedLogPssKb` | {'int': 3608} |
| `boxNodeOtherPssKb` | {'int': 3608} |
| `cookiePersistPssKb` | {'int': 3608} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3608} |
| `execDaemonWindowProcesses` | {'int': 3608} |
| `execDaemonWindowPssKb` | {'int': 3608} |
| `kind` | {'str': 3608} |
| `playwrightServerPssKb` | {'int': 3608} |
| `playwrightWorkerPssKb` | {'int': 3608} |
| `sandHostPssKb` | {'int': 3608} |
| `sessionSyncPssKb` | {'int': 3608} |
| `supervisorPssKb` | {'int': 3608} |
| `uaGovernorPssKb` | {'int': 3608} |
| `unrecognizedNodeProcesses` | {'int': 3608} |
| `unrecognizedNodePssKb` | {'int': 3608} |
| `webBotAuthPssKb` | {'int': 3608} |
| `windowRouterPssKb` | {'int': 3608} |
| `xfcePanelPssKb` | {'int': 3608} |
| `xvfbPssKb` | {'int': 3608} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 857} |
| `kind` | {'str': 857} |
| `source` | {'str': 857} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3608 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
