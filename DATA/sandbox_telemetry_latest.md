# sandbox_telemetry_parse — 2026-12-16 16:33:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3814421 lines=8319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3719 |
| `process_role_sample` | 3719 |
| `store_fuse_start` | 871 |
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
| `chromeBrowserPssKb` | {'int': 3719} |
| `chromeGpuPssKb` | {'int': 3719} |
| `chromeOtherPssKb` | {'int': 3719} |
| `chromeProcesses` | {'int': 3719} |
| `chromeProfiles` | {'int': 3719} |
| `chromeRendererMaxPssKb` | {'int': 3719} |
| `chromeRendererPssKb` | {'int': 3719} |
| `chromeRenderers` | {'int': 3719} |
| `chromeTabs` | {'int': 3719} |
| `chromeTabsProbedProfiles` | {'int': 3719} |
| `chromeUtilityPssKb` | {'int': 3719} |
| `desktopPssKb` | {'int': 3719} |
| `hostPssKb` | {'int': 3719} |
| `kind` | {'str': 3719} |
| `memAvailableKb` | {'int': 3719} |
| `memTotalKb` | {'int': 3719} |
| `otherPssKb` | {'int': 3719} |
| `processes` | {'int': 3719} |
| `pssFallbackProcesses` | {'int': 3719} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3719} |
| `boundedLogPssKb` | {'int': 3719} |
| `boxNodeOtherPssKb` | {'int': 3719} |
| `cookiePersistPssKb` | {'int': 3719} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3719} |
| `execDaemonWindowProcesses` | {'int': 3719} |
| `execDaemonWindowPssKb` | {'int': 3719} |
| `kind` | {'str': 3719} |
| `playwrightServerPssKb` | {'int': 3719} |
| `playwrightWorkerPssKb` | {'int': 3719} |
| `sandHostPssKb` | {'int': 3719} |
| `sessionSyncPssKb` | {'int': 3719} |
| `supervisorPssKb` | {'int': 3719} |
| `uaGovernorPssKb` | {'int': 3719} |
| `unrecognizedNodeProcesses` | {'int': 3719} |
| `unrecognizedNodePssKb` | {'int': 3719} |
| `webBotAuthPssKb` | {'int': 3719} |
| `windowRouterPssKb` | {'int': 3719} |
| `xfcePanelPssKb` | {'int': 3719} |
| `xvfbPssKb` | {'int': 3719} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3719 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
