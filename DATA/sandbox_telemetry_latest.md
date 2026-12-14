# sandbox_telemetry_parse — 2026-12-14 20:57:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1920729 lines=4235
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1875 |
| `process_role_sample` | 1875 |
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
| `chromeBrowserPssKb` | {'int': 1875} |
| `chromeGpuPssKb` | {'int': 1875} |
| `chromeOtherPssKb` | {'int': 1875} |
| `chromeProcesses` | {'int': 1875} |
| `chromeProfiles` | {'int': 1875} |
| `chromeRendererMaxPssKb` | {'int': 1875} |
| `chromeRendererPssKb` | {'int': 1875} |
| `chromeRenderers` | {'int': 1875} |
| `chromeTabs` | {'int': 1875} |
| `chromeTabsProbedProfiles` | {'int': 1875} |
| `chromeUtilityPssKb` | {'int': 1875} |
| `desktopPssKb` | {'int': 1875} |
| `hostPssKb` | {'int': 1875} |
| `kind` | {'str': 1875} |
| `memAvailableKb` | {'int': 1875} |
| `memTotalKb` | {'int': 1875} |
| `otherPssKb` | {'int': 1875} |
| `processes` | {'int': 1875} |
| `pssFallbackProcesses` | {'int': 1875} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1875} |
| `boundedLogPssKb` | {'int': 1875} |
| `boxNodeOtherPssKb` | {'int': 1875} |
| `cookiePersistPssKb` | {'int': 1875} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1875} |
| `execDaemonWindowProcesses` | {'int': 1875} |
| `execDaemonWindowPssKb` | {'int': 1875} |
| `kind` | {'str': 1875} |
| `playwrightServerPssKb` | {'int': 1875} |
| `playwrightWorkerPssKb` | {'int': 1875} |
| `sandHostPssKb` | {'int': 1875} |
| `sessionSyncPssKb` | {'int': 1875} |
| `supervisorPssKb` | {'int': 1875} |
| `uaGovernorPssKb` | {'int': 1875} |
| `unrecognizedNodeProcesses` | {'int': 1875} |
| `unrecognizedNodePssKb` | {'int': 1875} |
| `webBotAuthPssKb` | {'int': 1875} |
| `windowRouterPssKb` | {'int': 1875} |
| `xfcePanelPssKb` | {'int': 1875} |
| `xvfbPssKb` | {'int': 1875} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 477} |
| `kind` | {'str': 477} |
| `source` | {'str': 477} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1875 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
