# sandbox_telemetry_parse — 2026-12-16 11:46:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3594219 lines=7852
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3504 |
| `process_role_sample` | 3504 |
| `store_fuse_start` | 834 |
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
| `chromeBrowserPssKb` | {'int': 3504} |
| `chromeGpuPssKb` | {'int': 3504} |
| `chromeOtherPssKb` | {'int': 3504} |
| `chromeProcesses` | {'int': 3504} |
| `chromeProfiles` | {'int': 3504} |
| `chromeRendererMaxPssKb` | {'int': 3504} |
| `chromeRendererPssKb` | {'int': 3504} |
| `chromeRenderers` | {'int': 3504} |
| `chromeTabs` | {'int': 3504} |
| `chromeTabsProbedProfiles` | {'int': 3504} |
| `chromeUtilityPssKb` | {'int': 3504} |
| `desktopPssKb` | {'int': 3504} |
| `hostPssKb` | {'int': 3504} |
| `kind` | {'str': 3504} |
| `memAvailableKb` | {'int': 3504} |
| `memTotalKb` | {'int': 3504} |
| `otherPssKb` | {'int': 3504} |
| `processes` | {'int': 3504} |
| `pssFallbackProcesses` | {'int': 3504} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3504} |
| `boundedLogPssKb` | {'int': 3504} |
| `boxNodeOtherPssKb` | {'int': 3504} |
| `cookiePersistPssKb` | {'int': 3504} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3504} |
| `execDaemonWindowProcesses` | {'int': 3504} |
| `execDaemonWindowPssKb` | {'int': 3504} |
| `kind` | {'str': 3504} |
| `playwrightServerPssKb` | {'int': 3504} |
| `playwrightWorkerPssKb` | {'int': 3504} |
| `sandHostPssKb` | {'int': 3504} |
| `sessionSyncPssKb` | {'int': 3504} |
| `supervisorPssKb` | {'int': 3504} |
| `uaGovernorPssKb` | {'int': 3504} |
| `unrecognizedNodeProcesses` | {'int': 3504} |
| `unrecognizedNodePssKb` | {'int': 3504} |
| `webBotAuthPssKb` | {'int': 3504} |
| `windowRouterPssKb` | {'int': 3504} |
| `xfcePanelPssKb` | {'int': 3504} |
| `xvfbPssKb` | {'int': 3504} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 834} |
| `kind` | {'str': 834} |
| `source` | {'str': 834} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3504 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
