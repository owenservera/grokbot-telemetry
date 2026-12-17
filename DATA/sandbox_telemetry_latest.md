# sandbox_telemetry_parse — 2026-12-17 09:24:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4596937 lines=9991
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4482 |
| `process_role_sample` | 4482 |
| `store_fuse_start` | 1017 |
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
| `chromeBrowserPssKb` | {'int': 4482} |
| `chromeGpuPssKb` | {'int': 4482} |
| `chromeOtherPssKb` | {'int': 4482} |
| `chromeProcesses` | {'int': 4482} |
| `chromeProfiles` | {'int': 4482} |
| `chromeRendererMaxPssKb` | {'int': 4482} |
| `chromeRendererPssKb` | {'int': 4482} |
| `chromeRenderers` | {'int': 4482} |
| `chromeTabs` | {'int': 4482} |
| `chromeTabsProbedProfiles` | {'int': 4482} |
| `chromeUtilityPssKb` | {'int': 4482} |
| `desktopPssKb` | {'int': 4482} |
| `hostPssKb` | {'int': 4482} |
| `kind` | {'str': 4482} |
| `memAvailableKb` | {'int': 4482} |
| `memTotalKb` | {'int': 4482} |
| `otherPssKb` | {'int': 4482} |
| `processes` | {'int': 4482} |
| `pssFallbackProcesses` | {'int': 4482} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4482} |
| `boundedLogPssKb` | {'int': 4482} |
| `boxNodeOtherPssKb` | {'int': 4482} |
| `cookiePersistPssKb` | {'int': 4482} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4482} |
| `execDaemonWindowProcesses` | {'int': 4482} |
| `execDaemonWindowPssKb` | {'int': 4482} |
| `kind` | {'str': 4482} |
| `playwrightServerPssKb` | {'int': 4482} |
| `playwrightWorkerPssKb` | {'int': 4482} |
| `sandHostPssKb` | {'int': 4482} |
| `sessionSyncPssKb` | {'int': 4482} |
| `supervisorPssKb` | {'int': 4482} |
| `uaGovernorPssKb` | {'int': 4482} |
| `unrecognizedNodeProcesses` | {'int': 4482} |
| `unrecognizedNodePssKb` | {'int': 4482} |
| `webBotAuthPssKb` | {'int': 4482} |
| `windowRouterPssKb` | {'int': 4482} |
| `xfcePanelPssKb` | {'int': 4482} |
| `xvfbPssKb` | {'int': 4482} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1017} |
| `kind` | {'str': 1017} |
| `source` | {'str': 1017} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4482 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
