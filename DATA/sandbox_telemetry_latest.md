# sandbox_telemetry_parse — 2026-12-17 16:04:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4901802 lines=10646
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4779 |
| `process_role_sample` | 4779 |
| `store_fuse_start` | 1078 |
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
| `chromeBrowserPssKb` | {'int': 4779} |
| `chromeGpuPssKb` | {'int': 4779} |
| `chromeOtherPssKb` | {'int': 4779} |
| `chromeProcesses` | {'int': 4779} |
| `chromeProfiles` | {'int': 4779} |
| `chromeRendererMaxPssKb` | {'int': 4779} |
| `chromeRendererPssKb` | {'int': 4779} |
| `chromeRenderers` | {'int': 4779} |
| `chromeTabs` | {'int': 4779} |
| `chromeTabsProbedProfiles` | {'int': 4779} |
| `chromeUtilityPssKb` | {'int': 4779} |
| `desktopPssKb` | {'int': 4779} |
| `hostPssKb` | {'int': 4779} |
| `kind` | {'str': 4779} |
| `memAvailableKb` | {'int': 4779} |
| `memTotalKb` | {'int': 4779} |
| `otherPssKb` | {'int': 4779} |
| `processes` | {'int': 4779} |
| `pssFallbackProcesses` | {'int': 4779} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4779} |
| `boundedLogPssKb` | {'int': 4779} |
| `boxNodeOtherPssKb` | {'int': 4779} |
| `cookiePersistPssKb` | {'int': 4779} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4779} |
| `execDaemonWindowProcesses` | {'int': 4779} |
| `execDaemonWindowPssKb` | {'int': 4779} |
| `kind` | {'str': 4779} |
| `playwrightServerPssKb` | {'int': 4779} |
| `playwrightWorkerPssKb` | {'int': 4779} |
| `sandHostPssKb` | {'int': 4779} |
| `sessionSyncPssKb` | {'int': 4779} |
| `supervisorPssKb` | {'int': 4779} |
| `uaGovernorPssKb` | {'int': 4779} |
| `unrecognizedNodeProcesses` | {'int': 4779} |
| `unrecognizedNodePssKb` | {'int': 4779} |
| `webBotAuthPssKb` | {'int': 4779} |
| `windowRouterPssKb` | {'int': 4779} |
| `xfcePanelPssKb` | {'int': 4779} |
| `xvfbPssKb` | {'int': 4779} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1078} |
| `kind` | {'str': 1078} |
| `source` | {'str': 1078} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4779 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
