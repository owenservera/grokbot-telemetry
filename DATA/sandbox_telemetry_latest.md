# sandbox_telemetry_parse — 2026-12-16 22:17:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4074887 lines=8875
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3973 |
| `process_role_sample` | 3973 |
| `store_fuse_start` | 919 |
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
| `chromeBrowserPssKb` | {'int': 3973} |
| `chromeGpuPssKb` | {'int': 3973} |
| `chromeOtherPssKb` | {'int': 3973} |
| `chromeProcesses` | {'int': 3973} |
| `chromeProfiles` | {'int': 3973} |
| `chromeRendererMaxPssKb` | {'int': 3973} |
| `chromeRendererPssKb` | {'int': 3973} |
| `chromeRenderers` | {'int': 3973} |
| `chromeTabs` | {'int': 3973} |
| `chromeTabsProbedProfiles` | {'int': 3973} |
| `chromeUtilityPssKb` | {'int': 3973} |
| `desktopPssKb` | {'int': 3973} |
| `hostPssKb` | {'int': 3973} |
| `kind` | {'str': 3973} |
| `memAvailableKb` | {'int': 3973} |
| `memTotalKb` | {'int': 3973} |
| `otherPssKb` | {'int': 3973} |
| `processes` | {'int': 3973} |
| `pssFallbackProcesses` | {'int': 3973} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3973} |
| `boundedLogPssKb` | {'int': 3973} |
| `boxNodeOtherPssKb` | {'int': 3973} |
| `cookiePersistPssKb` | {'int': 3973} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3973} |
| `execDaemonWindowProcesses` | {'int': 3973} |
| `execDaemonWindowPssKb` | {'int': 3973} |
| `kind` | {'str': 3973} |
| `playwrightServerPssKb` | {'int': 3973} |
| `playwrightWorkerPssKb` | {'int': 3973} |
| `sandHostPssKb` | {'int': 3973} |
| `sessionSyncPssKb` | {'int': 3973} |
| `supervisorPssKb` | {'int': 3973} |
| `uaGovernorPssKb` | {'int': 3973} |
| `unrecognizedNodeProcesses` | {'int': 3973} |
| `unrecognizedNodePssKb` | {'int': 3973} |
| `webBotAuthPssKb` | {'int': 3973} |
| `windowRouterPssKb` | {'int': 3973} |
| `xfcePanelPssKb` | {'int': 3973} |
| `xvfbPssKb` | {'int': 3973} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 919} |
| `kind` | {'str': 919} |
| `source` | {'str': 919} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3973 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
