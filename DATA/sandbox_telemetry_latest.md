# sandbox_telemetry_parse — 2026-12-16 18:00:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3881856 lines=8460
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3785 |
| `process_role_sample` | 3785 |
| `store_fuse_start` | 880 |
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
| `chromeBrowserPssKb` | {'int': 3785} |
| `chromeGpuPssKb` | {'int': 3785} |
| `chromeOtherPssKb` | {'int': 3785} |
| `chromeProcesses` | {'int': 3785} |
| `chromeProfiles` | {'int': 3785} |
| `chromeRendererMaxPssKb` | {'int': 3785} |
| `chromeRendererPssKb` | {'int': 3785} |
| `chromeRenderers` | {'int': 3785} |
| `chromeTabs` | {'int': 3785} |
| `chromeTabsProbedProfiles` | {'int': 3785} |
| `chromeUtilityPssKb` | {'int': 3785} |
| `desktopPssKb` | {'int': 3785} |
| `hostPssKb` | {'int': 3785} |
| `kind` | {'str': 3785} |
| `memAvailableKb` | {'int': 3785} |
| `memTotalKb` | {'int': 3785} |
| `otherPssKb` | {'int': 3785} |
| `processes` | {'int': 3785} |
| `pssFallbackProcesses` | {'int': 3785} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3785} |
| `boundedLogPssKb` | {'int': 3785} |
| `boxNodeOtherPssKb` | {'int': 3785} |
| `cookiePersistPssKb` | {'int': 3785} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3785} |
| `execDaemonWindowProcesses` | {'int': 3785} |
| `execDaemonWindowPssKb` | {'int': 3785} |
| `kind` | {'str': 3785} |
| `playwrightServerPssKb` | {'int': 3785} |
| `playwrightWorkerPssKb` | {'int': 3785} |
| `sandHostPssKb` | {'int': 3785} |
| `sessionSyncPssKb` | {'int': 3785} |
| `supervisorPssKb` | {'int': 3785} |
| `uaGovernorPssKb` | {'int': 3785} |
| `unrecognizedNodeProcesses` | {'int': 3785} |
| `unrecognizedNodePssKb` | {'int': 3785} |
| `webBotAuthPssKb` | {'int': 3785} |
| `windowRouterPssKb` | {'int': 3785} |
| `xfcePanelPssKb` | {'int': 3785} |
| `xvfbPssKb` | {'int': 3785} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 880} |
| `kind` | {'str': 880} |
| `source` | {'str': 880} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3785 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
