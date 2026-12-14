# sandbox_telemetry_parse — 2026-12-14 20:56:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1919719 lines=4233
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1874 |
| `process_role_sample` | 1874 |
| `store_fuse_start` | 477 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1874} |
| `chromeGpuPssKb` | {'int': 1874} |
| `chromeOtherPssKb` | {'int': 1874} |
| `chromeProcesses` | {'int': 1874} |
| `chromeProfiles` | {'int': 1874} |
| `chromeRendererMaxPssKb` | {'int': 1874} |
| `chromeRendererPssKb` | {'int': 1874} |
| `chromeRenderers` | {'int': 1874} |
| `chromeTabs` | {'int': 1874} |
| `chromeTabsProbedProfiles` | {'int': 1874} |
| `chromeUtilityPssKb` | {'int': 1874} |
| `desktopPssKb` | {'int': 1874} |
| `hostPssKb` | {'int': 1874} |
| `kind` | {'str': 1874} |
| `memAvailableKb` | {'int': 1874} |
| `memTotalKb` | {'int': 1874} |
| `otherPssKb` | {'int': 1874} |
| `processes` | {'int': 1874} |
| `pssFallbackProcesses` | {'int': 1874} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1874} |
| `boundedLogPssKb` | {'int': 1874} |
| `boxNodeOtherPssKb` | {'int': 1874} |
| `cookiePersistPssKb` | {'int': 1874} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1874} |
| `execDaemonWindowProcesses` | {'int': 1874} |
| `execDaemonWindowPssKb` | {'int': 1874} |
| `kind` | {'str': 1874} |
| `playwrightServerPssKb` | {'int': 1874} |
| `playwrightWorkerPssKb` | {'int': 1874} |
| `sandHostPssKb` | {'int': 1874} |
| `sessionSyncPssKb` | {'int': 1874} |
| `supervisorPssKb` | {'int': 1874} |
| `uaGovernorPssKb` | {'int': 1874} |
| `unrecognizedNodeProcesses` | {'int': 1874} |
| `unrecognizedNodePssKb` | {'int': 1874} |
| `webBotAuthPssKb` | {'int': 1874} |
| `windowRouterPssKb` | {'int': 1874} |
| `xfcePanelPssKb` | {'int': 1874} |
| `xvfbPssKb` | {'int': 1874} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 477} |
| `kind` | {'str': 477} |
| `source` | {'str': 477} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1874 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
