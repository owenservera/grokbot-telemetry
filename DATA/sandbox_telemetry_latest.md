# sandbox_telemetry_parse — 2026-12-18 22:14:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6191652 lines=13437
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6039 |
| `process_role_sample` | 6039 |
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
| `chromeBrowserPssKb` | {'int': 6039} |
| `chromeGpuPssKb` | {'int': 6039} |
| `chromeOtherPssKb` | {'int': 6039} |
| `chromeProcesses` | {'int': 6039} |
| `chromeProfiles` | {'int': 6039} |
| `chromeRendererMaxPssKb` | {'int': 6039} |
| `chromeRendererPssKb` | {'int': 6039} |
| `chromeRenderers` | {'int': 6039} |
| `chromeTabs` | {'int': 6039} |
| `chromeTabsProbedProfiles` | {'int': 6039} |
| `chromeUtilityPssKb` | {'int': 6039} |
| `desktopPssKb` | {'int': 6039} |
| `hostPssKb` | {'int': 6039} |
| `kind` | {'str': 6039} |
| `memAvailableKb` | {'int': 6039} |
| `memTotalKb` | {'int': 6039} |
| `otherPssKb` | {'int': 6039} |
| `processes` | {'int': 6039} |
| `pssFallbackProcesses` | {'int': 6039} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6039} |
| `boundedLogPssKb` | {'int': 6039} |
| `boxNodeOtherPssKb` | {'int': 6039} |
| `cookiePersistPssKb` | {'int': 6039} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6039} |
| `execDaemonWindowProcesses` | {'int': 6039} |
| `execDaemonWindowPssKb` | {'int': 6039} |
| `kind` | {'str': 6039} |
| `playwrightServerPssKb` | {'int': 6039} |
| `playwrightWorkerPssKb` | {'int': 6039} |
| `sandHostPssKb` | {'int': 6039} |
| `sessionSyncPssKb` | {'int': 6039} |
| `supervisorPssKb` | {'int': 6039} |
| `uaGovernorPssKb` | {'int': 6039} |
| `unrecognizedNodeProcesses` | {'int': 6039} |
| `unrecognizedNodePssKb` | {'int': 6039} |
| `webBotAuthPssKb` | {'int': 6039} |
| `windowRouterPssKb` | {'int': 6039} |
| `xfcePanelPssKb` | {'int': 6039} |
| `xvfbPssKb` | {'int': 6039} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1349} |
| `kind` | {'str': 1349} |
| `source` | {'str': 1349} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6039 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
