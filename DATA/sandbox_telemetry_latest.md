# sandbox_telemetry_parse — 2026-12-16 11:17:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3570721 lines=7803
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3481 |
| `process_role_sample` | 3481 |
| `store_fuse_start` | 831 |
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
| `chromeBrowserPssKb` | {'int': 3481} |
| `chromeGpuPssKb` | {'int': 3481} |
| `chromeOtherPssKb` | {'int': 3481} |
| `chromeProcesses` | {'int': 3481} |
| `chromeProfiles` | {'int': 3481} |
| `chromeRendererMaxPssKb` | {'int': 3481} |
| `chromeRendererPssKb` | {'int': 3481} |
| `chromeRenderers` | {'int': 3481} |
| `chromeTabs` | {'int': 3481} |
| `chromeTabsProbedProfiles` | {'int': 3481} |
| `chromeUtilityPssKb` | {'int': 3481} |
| `desktopPssKb` | {'int': 3481} |
| `hostPssKb` | {'int': 3481} |
| `kind` | {'str': 3481} |
| `memAvailableKb` | {'int': 3481} |
| `memTotalKb` | {'int': 3481} |
| `otherPssKb` | {'int': 3481} |
| `processes` | {'int': 3481} |
| `pssFallbackProcesses` | {'int': 3481} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3481} |
| `boundedLogPssKb` | {'int': 3481} |
| `boxNodeOtherPssKb` | {'int': 3481} |
| `cookiePersistPssKb` | {'int': 3481} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3481} |
| `execDaemonWindowProcesses` | {'int': 3481} |
| `execDaemonWindowPssKb` | {'int': 3481} |
| `kind` | {'str': 3481} |
| `playwrightServerPssKb` | {'int': 3481} |
| `playwrightWorkerPssKb` | {'int': 3481} |
| `sandHostPssKb` | {'int': 3481} |
| `sessionSyncPssKb` | {'int': 3481} |
| `supervisorPssKb` | {'int': 3481} |
| `uaGovernorPssKb` | {'int': 3481} |
| `unrecognizedNodeProcesses` | {'int': 3481} |
| `unrecognizedNodePssKb` | {'int': 3481} |
| `webBotAuthPssKb` | {'int': 3481} |
| `windowRouterPssKb` | {'int': 3481} |
| `xfcePanelPssKb` | {'int': 3481} |
| `xvfbPssKb` | {'int': 3481} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 831} |
| `kind` | {'str': 831} |
| `source` | {'str': 831} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3481 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
