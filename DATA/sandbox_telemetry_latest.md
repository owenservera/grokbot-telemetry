# sandbox_telemetry_parse — 2026-12-16 16:12:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3793179 lines=8277
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3698 |
| `process_role_sample` | 3698 |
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
| `chromeBrowserPssKb` | {'int': 3698} |
| `chromeGpuPssKb` | {'int': 3698} |
| `chromeOtherPssKb` | {'int': 3698} |
| `chromeProcesses` | {'int': 3698} |
| `chromeProfiles` | {'int': 3698} |
| `chromeRendererMaxPssKb` | {'int': 3698} |
| `chromeRendererPssKb` | {'int': 3698} |
| `chromeRenderers` | {'int': 3698} |
| `chromeTabs` | {'int': 3698} |
| `chromeTabsProbedProfiles` | {'int': 3698} |
| `chromeUtilityPssKb` | {'int': 3698} |
| `desktopPssKb` | {'int': 3698} |
| `hostPssKb` | {'int': 3698} |
| `kind` | {'str': 3698} |
| `memAvailableKb` | {'int': 3698} |
| `memTotalKb` | {'int': 3698} |
| `otherPssKb` | {'int': 3698} |
| `processes` | {'int': 3698} |
| `pssFallbackProcesses` | {'int': 3698} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3698} |
| `boundedLogPssKb` | {'int': 3698} |
| `boxNodeOtherPssKb` | {'int': 3698} |
| `cookiePersistPssKb` | {'int': 3698} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3698} |
| `execDaemonWindowProcesses` | {'int': 3698} |
| `execDaemonWindowPssKb` | {'int': 3698} |
| `kind` | {'str': 3698} |
| `playwrightServerPssKb` | {'int': 3698} |
| `playwrightWorkerPssKb` | {'int': 3698} |
| `sandHostPssKb` | {'int': 3698} |
| `sessionSyncPssKb` | {'int': 3698} |
| `supervisorPssKb` | {'int': 3698} |
| `uaGovernorPssKb` | {'int': 3698} |
| `unrecognizedNodeProcesses` | {'int': 3698} |
| `unrecognizedNodePssKb` | {'int': 3698} |
| `webBotAuthPssKb` | {'int': 3698} |
| `windowRouterPssKb` | {'int': 3698} |
| `xfcePanelPssKb` | {'int': 3698} |
| `xvfbPssKb` | {'int': 3698} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3698 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
