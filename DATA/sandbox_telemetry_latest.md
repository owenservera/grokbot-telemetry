# sandbox_telemetry_parse — 2026-12-16 11:36:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3586985 lines=7836
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3497 |
| `process_role_sample` | 3497 |
| `store_fuse_start` | 832 |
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
| `chromeBrowserPssKb` | {'int': 3497} |
| `chromeGpuPssKb` | {'int': 3497} |
| `chromeOtherPssKb` | {'int': 3497} |
| `chromeProcesses` | {'int': 3497} |
| `chromeProfiles` | {'int': 3497} |
| `chromeRendererMaxPssKb` | {'int': 3497} |
| `chromeRendererPssKb` | {'int': 3497} |
| `chromeRenderers` | {'int': 3497} |
| `chromeTabs` | {'int': 3497} |
| `chromeTabsProbedProfiles` | {'int': 3497} |
| `chromeUtilityPssKb` | {'int': 3497} |
| `desktopPssKb` | {'int': 3497} |
| `hostPssKb` | {'int': 3497} |
| `kind` | {'str': 3497} |
| `memAvailableKb` | {'int': 3497} |
| `memTotalKb` | {'int': 3497} |
| `otherPssKb` | {'int': 3497} |
| `processes` | {'int': 3497} |
| `pssFallbackProcesses` | {'int': 3497} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3497} |
| `boundedLogPssKb` | {'int': 3497} |
| `boxNodeOtherPssKb` | {'int': 3497} |
| `cookiePersistPssKb` | {'int': 3497} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3497} |
| `execDaemonWindowProcesses` | {'int': 3497} |
| `execDaemonWindowPssKb` | {'int': 3497} |
| `kind` | {'str': 3497} |
| `playwrightServerPssKb` | {'int': 3497} |
| `playwrightWorkerPssKb` | {'int': 3497} |
| `sandHostPssKb` | {'int': 3497} |
| `sessionSyncPssKb` | {'int': 3497} |
| `supervisorPssKb` | {'int': 3497} |
| `uaGovernorPssKb` | {'int': 3497} |
| `unrecognizedNodeProcesses` | {'int': 3497} |
| `unrecognizedNodePssKb` | {'int': 3497} |
| `webBotAuthPssKb` | {'int': 3497} |
| `windowRouterPssKb` | {'int': 3497} |
| `xfcePanelPssKb` | {'int': 3497} |
| `xvfbPssKb` | {'int': 3497} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 832} |
| `kind` | {'str': 832} |
| `source` | {'str': 832} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3497 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
