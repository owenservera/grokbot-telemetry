# sandbox_telemetry_parse — 2026-12-18 22:19:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6196682 lines=13447
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6044 |
| `process_role_sample` | 6044 |
| `store_fuse_start` | 1349 |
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
| `chromeBrowserPssKb` | {'int': 6044} |
| `chromeGpuPssKb` | {'int': 6044} |
| `chromeOtherPssKb` | {'int': 6044} |
| `chromeProcesses` | {'int': 6044} |
| `chromeProfiles` | {'int': 6044} |
| `chromeRendererMaxPssKb` | {'int': 6044} |
| `chromeRendererPssKb` | {'int': 6044} |
| `chromeRenderers` | {'int': 6044} |
| `chromeTabs` | {'int': 6044} |
| `chromeTabsProbedProfiles` | {'int': 6044} |
| `chromeUtilityPssKb` | {'int': 6044} |
| `desktopPssKb` | {'int': 6044} |
| `hostPssKb` | {'int': 6044} |
| `kind` | {'str': 6044} |
| `memAvailableKb` | {'int': 6044} |
| `memTotalKb` | {'int': 6044} |
| `otherPssKb` | {'int': 6044} |
| `processes` | {'int': 6044} |
| `pssFallbackProcesses` | {'int': 6044} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6044} |
| `boundedLogPssKb` | {'int': 6044} |
| `boxNodeOtherPssKb` | {'int': 6044} |
| `cookiePersistPssKb` | {'int': 6044} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6044} |
| `execDaemonWindowProcesses` | {'int': 6044} |
| `execDaemonWindowPssKb` | {'int': 6044} |
| `kind` | {'str': 6044} |
| `playwrightServerPssKb` | {'int': 6044} |
| `playwrightWorkerPssKb` | {'int': 6044} |
| `sandHostPssKb` | {'int': 6044} |
| `sessionSyncPssKb` | {'int': 6044} |
| `supervisorPssKb` | {'int': 6044} |
| `uaGovernorPssKb` | {'int': 6044} |
| `unrecognizedNodeProcesses` | {'int': 6044} |
| `unrecognizedNodePssKb` | {'int': 6044} |
| `webBotAuthPssKb` | {'int': 6044} |
| `windowRouterPssKb` | {'int': 6044} |
| `xfcePanelPssKb` | {'int': 6044} |
| `xvfbPssKb` | {'int': 6044} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1349} |
| `kind` | {'str': 1349} |
| `source` | {'str': 1349} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6044 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
