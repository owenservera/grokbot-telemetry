# sandbox_telemetry_parse — 2026-12-18 08:44:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5636864 lines=12227
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5497 |
| `process_role_sample` | 5497 |
| `store_fuse_start` | 1223 |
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
| `chromeBrowserPssKb` | {'int': 5497} |
| `chromeGpuPssKb` | {'int': 5497} |
| `chromeOtherPssKb` | {'int': 5497} |
| `chromeProcesses` | {'int': 5497} |
| `chromeProfiles` | {'int': 5497} |
| `chromeRendererMaxPssKb` | {'int': 5497} |
| `chromeRendererPssKb` | {'int': 5497} |
| `chromeRenderers` | {'int': 5497} |
| `chromeTabs` | {'int': 5497} |
| `chromeTabsProbedProfiles` | {'int': 5497} |
| `chromeUtilityPssKb` | {'int': 5497} |
| `desktopPssKb` | {'int': 5497} |
| `hostPssKb` | {'int': 5497} |
| `kind` | {'str': 5497} |
| `memAvailableKb` | {'int': 5497} |
| `memTotalKb` | {'int': 5497} |
| `otherPssKb` | {'int': 5497} |
| `processes` | {'int': 5497} |
| `pssFallbackProcesses` | {'int': 5497} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5497} |
| `boundedLogPssKb` | {'int': 5497} |
| `boxNodeOtherPssKb` | {'int': 5497} |
| `cookiePersistPssKb` | {'int': 5497} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5497} |
| `execDaemonWindowProcesses` | {'int': 5497} |
| `execDaemonWindowPssKb` | {'int': 5497} |
| `kind` | {'str': 5497} |
| `playwrightServerPssKb` | {'int': 5497} |
| `playwrightWorkerPssKb` | {'int': 5497} |
| `sandHostPssKb` | {'int': 5497} |
| `sessionSyncPssKb` | {'int': 5497} |
| `supervisorPssKb` | {'int': 5497} |
| `uaGovernorPssKb` | {'int': 5497} |
| `unrecognizedNodeProcesses` | {'int': 5497} |
| `unrecognizedNodePssKb` | {'int': 5497} |
| `webBotAuthPssKb` | {'int': 5497} |
| `windowRouterPssKb` | {'int': 5497} |
| `xfcePanelPssKb` | {'int': 5497} |
| `xvfbPssKb` | {'int': 5497} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1223} |
| `kind` | {'str': 1223} |
| `source` | {'str': 1223} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5497 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
